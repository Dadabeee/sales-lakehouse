# Batch ETL pipeline (Bronze, Silver, Gold)

## What the pipeline does

- Raw transactions are read into Bronze, which is partitioned by `ingestion_date`; no business logic is applied at that stage.
- Silver is built with explicit casts, normalization of currency, handling of null promos, deduplication, and
  enforcement of data quality.
- The data products in Gold are:
  - revenue by day, for each store and currency
  - the 10 top products on each day, per currency
  - observed lifetime value of customers, per currency

## Example of the CLI (output kept locally)

```bash
python spark/batch/run_pipeline.py \
  --input-path data/generated/transactions.csv.gz \
  --input-format csv \
  --output-target local \
  --output-base-path data/lakehouse \
  --ingestion-date 2026-02-24 \
  --table-format parquet
```

## Example of the CLI (output to S3)

```bash
python spark/batch/run_pipeline.py \
  --input-path s3://raw-zone/transactions/2026-02-24/ \
  --input-format parquet \
  --output-target s3 \
  --output-base-path s3://retail-loyalty-lake/dev \
  --ingestion-date 2026-02-24 \
  --table-format parquet
```

## Idempotency

- A batch that can be replaced is one ingestion date. Replaying a date swaps out its Bronze partition, while other dates
  stay available.
- Every Bronze batch that is retained must have raw field types that are compatible. The proof uses CSV. Raw schema
  evolution that is unsupported, such as a quantity as a CSV string followed by a numeric quantity in JSON, is rejected
  before anything is written to Bronze, so normalize the new source first. Migrating a schema automatically is
  not something this implementation does.
- From every Bronze partition that is retained, Silver plus each of the three Gold datasets gets rebuilt. Static replacement of the
  whole, which is full, clears event dates and currencies that have become obsolete after a correction or a backfill,
  while history that is unrelated is kept. This small reference implementation spends effort on the full history to be
  explicitly correct; it is not an engine that merges incrementally.
- One logical sale is denoted by a transaction ID. The greatest event timestamp wins, and then the greatest ingestion
  date. Versions that are duplicates once normalized collapse to one. If two records share the latest version yet differ in business values, `DataQualityError` is raised, and price is never used to select a version.
- LTV is cumulative observed sales, with returns excluded. One current snapshot is kept, labelled with the greatest
  ingestion date retained. A backfill does not move that label backward. It is metadata about receipt, not a cutoff in
  event time.
- Gold includes `currency`. Revenue is never summed across currencies, products are never ranked across them, and no FX
  conversion takes place. Numeric fields stay as doubles, rounded to two places in Gold; this is for analytics and is
  not a financial ledger.
- Use a single writer. When validation fails, Bronze is kept for diagnosis and the Silver and Gold from before stay
  unchanged. If a write fails later, tables may be left partially published, and rerunning the corrected batch rebuilds
  them. Parquet has no multi-table commit that is atomic. Delta needs a runtime configured separately and uses
  `replaceWhere` for Bronze; the local Parquet proof does not cover operating in the cloud or with Delta.

## Proof of correctness that can be reproduced

```bash
.venv/bin/python scripts/verify_batch_history.py --output .tmp/batch-history-proof.json
```

Use Linux with Python 3.11 and Java 17, and `requirements-dev.txt`. Only its own temporary lakehouse is written by the
script, which runs real Spark and compares each Silver and Gold row against an independent oracle written in Python
with Decimal. What it tests: overlapping dates, exact retries, correction across dates, replay, replacement of an earlier
batch, invalid input that leaves earlier outputs untouched, and replay once repaired. The JSON of the proof is uploaded
by CI. The runtime of a tiny synthetic run is measured, with no claims about scale or SLA. On Windows, Spark may require
Hadoop binaries that are compatible and Python workers that work; helper tests on Windows do not prove that Parquet
executes.

Consumers have to honor the currency key. The dashboard uses `DASHBOARD_CURRENCY`, and ML training and scoring use
`--currency` along with a checkpoint that matches. Gold from before currency existed has to be rebuilt before ML loads
it. Rankings of products in Gold are the top 10 for each day, so a sum over a period is a ranking that is truncated, not
revenue across all products; that aggregate also has no attribution of products to stores.

## Data quality that fails fast

- By default, the pipeline raises an exception when a critical rule on quality fails.
- Rejected are: categories that are required but null or unsupported, quantities that are fractional or out of range,
  dates that are invalid, and prices or derived revenue that are NaN or infinite. Errors in the structure of a CSV use
  FAILFAST parsing. Conflicts between duplicate versions fail even when invalid records are being filtered.
- Turn off fail-fast only for investigations of backfills that are controlled:
  - `--no-fail-fast-quality`

## Profile for adaptive scaling

Sessions of batch Spark use workload profiles that are shared:
- `SPARK_WORKLOAD_PROFILE=cost_saver|balanced|high_throughput`
- `SPARK_MIN_EXECUTORS`
- `SPARK_INITIAL_EXECUTORS`
- `SPARK_MAX_EXECUTORS`
- `SPARK_SHUFFLE_PARTITIONS`

Control over cost and performance in Phase 3 is supported this way, with no change in code for each environment.
