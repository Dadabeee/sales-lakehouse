---
layout: default
title: Quickstart
---

# Getting started quickly

## 1. Clone, then bootstrap

```bash
git clone <repo-url>
cd sales-lakehouse
make init
```

## 2. Run the core checks

```bash
make format
make lint
make test
```

<figure class="screenshot">
  <img src="{{ '/assets/screenshots/quickstart-terminal.svg' | relative_url }}" alt="Output of the quickstart in a terminal">
  <figcaption>A sample terminal session for setting up locally and running the checks.</figcaption>
</figure>

## 3. Run the Spark ETL and the benchmarks

```bash
python spark/batch/run_pipeline.py \
  --input-path data/generated/transactions.csv.gz \
  --input-format csv \
  --output-target local \
  --output-base-path data/lakehouse \
  --ingestion-date 2026-02-25 \
  --table-format parquet

make benchmark-etl
```

## 4. Preview the UI (optional)

```bash
pip install -r dashboard/requirements.txt
streamlit run dashboard/app.py
```

<figure class="screenshot">
  <img src="{{ '/assets/screenshots/quickstart-dashboard.svg' | relative_url }}" alt="Screenshot of the dashboard in the quickstart">
  <figcaption>The reference analytics UI once the Gold and warehouse datasets are loaded.</figcaption>
</figure>

## 5. Trino federation stack (optional)

```bash
docker compose up -d warehouse hive-metastore spark trino
docker compose exec trino trino
```

Examples of federated SQL are in:
[`docs/federated-querying.md`]({{ site.repository_url }}/blob/{{ site.docs_default_branch }}/docs/federated-querying.md)
