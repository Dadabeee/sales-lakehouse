# Jobs that optimize Spark

## Automated compaction

The compaction job is [compact_tables.py](compact_tables.py).

What it is for:
- cutting down fragmentation from small files in Silver and Gold;
- moving the number of output files toward a target size;
- making scans of queries more efficient, and lowering overhead in compute and storage.

Datasets it supports:
- `silver/transactions`
- `gold/daily_revenue_by_store`
- `gold/top_10_products_by_day`
- `gold/customer_lifetime_value`

## Commands as examples

To compact only the latest partition, which is the default:

```bash
python spark/optimization/compact_tables.py \
  --base-path data/lakehouse \
  --table-format parquet \
  --target-file-size-mb 256
```

To compact the entire dataset:

```bash
python spark/optimization/compact_tables.py \
  --base-path s3://retail-loyalty-lakehouse-dev \
  --table-format parquet \
  --full-dataset \
  --target-file-size-mb 256 \
  --max-file-count 256
```

## Notes about adaptive scaling

Compaction takes its controls from the same Spark performance profile as batch and streaming do:
- `SPARK_WORKLOAD_PROFILE` (`cost_saver`, `balanced`, `high_throughput`)
- `SPARK_MIN_EXECUTORS`, `SPARK_INITIAL_EXECUTORS`, `SPARK_MAX_EXECUTORS`
- `SPARK_SHUFFLE_PARTITIONS`

The operational documents for Phase 3 describe these controls.
