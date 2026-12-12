# sales-lakehouse

A reference build for retail analytics. It has a PySpark batch pipeline (Bronze, Silver, Gold) that really runs on a
local machine, plus warehouse, orchestration, monitoring and BI pieces you can switch on if you want them.

What the [batch contract](spark/batch/README.md) guarantees: earlier ingestion dates are kept, cumulative analytical
outputs are rebuilt, CAD, USD and GBP amounts are kept apart, a transaction whose latest version is ambiguous is
rejected, and numeric values must be finite with required categories present. Parquet output needs a single writer, and
a write spanning several tables is not atomic. The optional configurations for cloud, Delta, streaming, dbt, Airflow
and ML do not amount to a deployed production service, and no SLA has been measured.

## Contents

- [Quick proof](#quick-proof)
- [What it is for](#what-it-is-for)
- [Data and scope](#data-and-scope)
- [Demo captures](#demo-captures)
- [Architecture](#architecture)
- [Directory map](#directory-map)
- [Setup](#setup)
- [Running it locally, step by step](#running-it-locally-step-by-step)
- [Operations](#operations)
- [Configuration](#configuration)
- [Benchmarks](#benchmarks)
- [ML with PyTorch](#ml-with-pytorch)
- [Chaos drills and SLA](#chaos-drills-and-sla)
- [Docs site on GitHub Pages](#docs-site-on-github-pages)
- [Standards and CI](#standards-and-ci)
- [Security](#security)
- [Further reading](#further-reading)

## Quick proof

To reproduce the bounded history proof on Linux you need Python 3.11 and Java 17:

```bash
python -m venv .venv
.venv/bin/python -m pip install -r requirements-dev.txt
.venv/bin/python scripts/verify_batch_history.py --output .tmp/batch-history-proof.json
```

Spark really runs here, and every Silver and Gold row is checked independently over overlapping batches, corrections,
replays, backfills and the repair of rejected input. The fixture is synthetic. The JSON output holds hashes of the
semantic output and of the inputs, the source revision, the environment, and the runtime that was measured. It
demonstrates correctness and is not a measurement of capacity. The unit, generator, integration and benchmark gates in CI
remain as they were.

## What it is for

It suits teams that want:

- a data platform in layers (`Bronze -> Silver -> Gold -> Warehouse -> BI`) where ownership boundaries are clear;
- local development that corresponds directly to the controls in CI/CD;
- strict gates over orchestration, quality, lineage, and operations on cost and performance.

What it provides:

- generation of synthetic transactions, normalization of real UCI data, and utilities for streaming;
- ETL in PySpark for batch, and pipelines in structured streaming;
- modelling of the warehouse in Postgres SQL, with a dbt layer for semantics and governance;
- Airflow DAGs for daily runs, backfills and promotion between environments;
- scans with Soda, monitoring with Prometheus and Grafana, and support for OpenLineage metadata;
- an executive dashboard that reads either the warehouse or Gold datasets;
- Trino federation spanning warehouse tables, parquet outputs of the lakehouse and snapshots in an external object store.

## Data and scope

Platform code and demo workflows that can be reproduced live here. Proprietary retail datasets from production are
**not** included.

Where data comes from in this repo:

- **Synthetic, the default:** transactions that are deterministic, produced by `ingestion/generator/generate.py`.
- **Real data, as an option:** the UCI Online Retail II CSV, converted to the canonical transaction shape by
  `ingestion/real/uci_online_retail.py`.
- **Screenshots for the demo:** made from a local run (`scripts/generate_readme_demos.py`) over synthetic source data
  and Gold outputs that are temporary.

Fields in the canonical transaction that ingestion and the Spark batch ETL expect:

- `transaction_id`, `ts_utc`, `store_id`, `customer_id`, `product_id`
- `quantity`, `unit_price`, `currency`, `payment_method`, `channel`, `promo_id`

Analytical datasets that get produced:

- `data/lakehouse/bronze/transactions`
- `data/lakehouse/silver/transactions`
- `data/lakehouse/gold/daily_revenue_by_store`
- `data/lakehouse/gold/top_10_products_by_day`
- `data/lakehouse/gold/customer_lifetime_value`

## Demo captures

These UI previews are historical and synthetic. The helper that builds them assembles small Gold tables directly, so
they are no evidence of Spark correctness or of the current contract for currencies:

![Quickstart Terminal Demo](docs-site/assets/screenshots/quickstart-terminal.png)

![Dashboard Demo](docs-site/assets/screenshots/quickstart-dashboard.png)

To regenerate the captures:

```bash
python scripts/generate_readme_demos.py
```

Walkthroughs elsewhere:

- [Quickstart guide](docs-site/quickstart.md)
- [Placeholder for a live demo](docs-site/live-demo.md)

## Architecture

The main flow is:

`sources -> ingestion -> bronze/silver/gold lakehouse -> warehouse/dbt marts -> dashboard`

Control planes for operations:

- Orchestration comes from Airflow DAGs whose promotion is driven by gates.
- For data quality there are fail-fast checks in Spark and scans with Soda.
- Observability covers CloudWatch, Prometheus, Alertmanager, Grafana and OpenLineage.
- Cost and performance are handled through compaction, adaptive Spark profiles, lifecycle rules and validation of policy.

Deeper dives:

- [Architecture notes](docs/architecture.md)
- [Platform evolution](docs/platform-evolution.md)
- [Cost and performance](docs/cost-performance.md)

## Directory map

| What it holds | Path |
|---|---|
| Normalization of synthetic and real sources, plus utilities for streaming ingestion. | `ingestion/` |
| Batch ETL taking raw input to Bronze, Silver and Gold outputs. | `spark/batch/` |
| Transformations in Structured Streaming over Kafka, producing Gold outputs. | `spark/streaming/` |
| Workflows that compact and optimize Silver and Gold datasets. | `spark/optimization/` |
| DDL for the star schema, index strategy, upsert logic and examples of analytical queries. | `warehouse/postgres/` |
| Models, tests, snapshots, semantic models, exposures and selectors for dbt. | `warehouse/dbt/` |
| DAGs for orchestration, workflows to promote, metadata of runs, and optimization. | `infra/airflow/` |
| Assets of the stack for monitoring and lineage (Prometheus, Grafana, Alertmanager, OpenLineage). | `infra/monitoring/` |
| Catalog configuration for Trino, enabling federated SQL across Postgres and Spark outputs. | `infra/trino/` |
| Templates for AWS environments, examples of IAM and policy, and helpers for runtime configuration. | `infra/aws/` |
| Definitions for Soda quality checks, and templates for routing alerts. | `quality/soda/` |
| Streamlit dashboard and the layer for data access that serves KPIs. | `dashboard/` |
| Scripts in PyTorch to train and score for ML on the Gold layer. | `models/` |
| Scripts for CI and validation: integration, governance, policy and quality. | `scripts/` |
| Unit tests for the logic of ingestion and of Spark transformations. | `tests/` |
| Documentation of benchmark scripts, and reports on performance that get generated. | `perf/` |
| Scripts for chaos experiments, templates of Gremlin payloads, and artifacts from drills. | `chaos/` |
| Site on GitHub Pages built with Jekyll for interactive documentation. | `docs-site/` |
| Guidance on architecture, setup of the cloud, CI/CD and operations. | `docs/` |

## Setup

### What you need

- Python 3.11
- Java 17
- `make`
- Docker and Docker Compose
- Git

### First-time setup

```bash
make init
```

This will:

- create `.venv`
- install the dependencies for development
- install the pre-commit hooks

### Check that the baseline works

```bash
make format
make lint
make test
make airflow-dag-validate
```

## Running it locally, step by step

### 1A. Produce synthetic source data (the default)

```bash
python ingestion/generator/generate.py \
  --mode batch \
  --rows 1000 \
  --seed 42 \
  --output-dir data/generated
```

### 1B. Alternatively, normalize real data from UCI Online Retail II

A CSV export from UCI Online Retail II can be turned into records in the canonical transaction shape like this:

```bash
python ingestion/real/uci_online_retail.py \
  --input-path data/raw/online_retail_ii.csv \
  --output-path data/generated/transactions.csv.gz \
  --currency GBP \
  --payment-method credit_card \
  --channel online
```

Source columns that it expects include `Invoice`/`InvoiceNo`, `StockCode`, `Quantity`, `InvoiceDate`, `Price`/`UnitPrice`, `Customer ID`/`CustomerID`, and `Country`.

Prices in [UCI Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii) are in sterling, which is why the converter defaults to GBP. If you pick another currency, only the label changes, and that is suitable only when the source was already converted; the tool does no FX conversion. Cancellations, sales that are not positive, customers that are missing or invalid, and values that are not finite are excluded. A country serves as a demo store identifier. Calendar timestamps in the CSV are taken to be UTC, and `--timestamp-format` defaults to `%m/%d/%Y %H:%M`, which has to agree with your export. The tool never guesses between month-first and day-first. The dataset does not establish actual instants in UTC. The proof ships without any real dataset.

### 2. Run the batch ETL (with either kind of input)

```bash
python spark/batch/run_pipeline.py \
  --input-path data/generated/transactions.csv.gz \
  --input-format csv \
  --output-target local \
  --output-base-path data/lakehouse \
  --ingestion-date <YYYY-MM-DD> \
  --table-format parquet
```

You should then find these Gold datasets under `data/lakehouse/gold/`:

- `daily_revenue_by_store`
- `top_10_products_by_day`
- `customer_lifetime_value`

### 3. Validate the integration

```bash
make test-integration
```

It confirms two things:

- the pipeline runs from source through to Gold;
- it fails fast when critical records are invalid.

### 4. Optionally, start the dashboard

```bash
pip install -r dashboard/requirements.txt
streamlit run dashboard/app.py
```

Modes for the source of dashboard data:

- `DASHBOARD_DATA_SOURCE=warehouse` (the default)
- `DASHBOARD_DATA_SOURCE=gold`

See [dashboard/README.md](dashboard/README.md) for details.

## Operations

### Airflow

Main workflows:

- a daily batch orchestration that is aware of datasets
- a workflow of its own for backfills
- promotion from `dev` to `stage` to `prod`, controlled by gates
- orchestration of cost and performance for Phase 3

To validate the DAG code:

```bash
make airflow-dag-validate
```

See [infra/airflow/README.md](infra/airflow/README.md).

### dbt

```bash
pip install -r requirements-dbt.txt
make dbt-build DBT_TARGET=dev
make dbt-docs DBT_TARGET=dev
make dbt-source-freshness DBT_TARGET=dev
make dbt-slim-ci DBT_TARGET=dev
make dbt-phase2-gate DBT_TARGET=dev
make dbt-governance-validate
```

See [warehouse/dbt/README.md](warehouse/dbt/README.md).

### Quality of data with Soda

```bash
pip install -r requirements-quality.txt
make soda-scan TARGET_ENV=dev
```

See [quality/soda/README.md](quality/soda/README.md).

### Monitoring and lineage

```bash
make monitoring-up
make monitoring-down
```

See [infra/monitoring/README.md](infra/monitoring/README.md).

### Training and retraining ML with PyTorch

```bash
pip install -r requirements-ml.txt
make ml-train
make ml-score
```

The Airflow DAG for retraining is `retail_ml_sales_retraining`.

Further reading:

- [docs/ml-integration.md](docs/ml-integration.md)
- [models/README.md](models/README.md)

### Targets for SLA

- SLA for ETL availability: **99.9% uptime each month** for batch ETL jobs that are scheduled.
- SLO for ETL recovery: after a failure of the orchestrator or of compute, recover within **30 minutes**.
- SLO for freshness: lag of `fact_sales` of **30 minutes** or less.

### Federated queries with Trino

```bash
docker compose up -d warehouse hive-metastore spark trino
docker compose exec trino trino
```

The guide to federation, with SQL examples, is [docs/federated-querying.md](docs/federated-querying.md).

### Controls for cost and performance

```bash
make phase3-policy-validate
make compact-lakehouse
```

See [spark/optimization/README.md](spark/optimization/README.md).

### Drills for chaos engineering

```bash
make chaos-airflow-partition CHAOS_DURATION_SECONDS=60 CHAOS_TARGET_CONTAINER=airflow-webserver
make chaos-spark-crash CHAOS_DURATION_SECONDS=60
```

The runbook for chaos, including the Gremlin integration, is covered here:

- [docs/chaos-engineering.md](docs/chaos-engineering.md)
- [chaos/README.md](chaos/README.md)

## Configuration

Everything is driven by the environment on purpose, so values specific to a deployment should never be hardcoded.

### Variables for the core platform

- `APP_ENV` (`dev`, `stage`, `prod`)
- `AWS_REGION`
- `AWS_PROFILE`
- `LAKEHOUSE_BUCKET`
- `LAKEHOUSE_PREFIX`
- `SPARK_WORKLOAD_PROFILE` (`cost_saver`, `balanced`, `high_throughput`)

### Airflow, and alerts

- `AIRFLOW_REPO_ROOT`
- `AIRFLOW_PYTHON_BIN`
- `AIRFLOW_ALERT_WEBHOOK_URL`
- `AIRFLOW_ALERT_SNS_TOPIC_ARN` (optional)
- `AIRFLOW_RUN_METADATA_PATH_TEMPLATE`

### Alerts from Soda

- `SODA_ALERT_WEBHOOK_URL`
- `SODA_ALERT_SNS_TOPIC_ARN` (optional)

### The dashboard

- `DASHBOARD_DATA_SOURCE`
- `WAREHOUSE_DSN`
- `WAREHOUSE_SCHEMA`
- `GOLD_BASE_PATH`
- `DASHBOARD_CURRENCY` (`CAD` by default, or `USD` or `GBP`; each monetary query uses a single currency)

### Federation with Trino

- `WAREHOUSE_POSTGRES_USER`
- `WAREHOUSE_POSTGRES_PASSWORD`
- `WAREHOUSE_POSTGRES_DB`
- `AWS_REGION`

### Training of ML

- `AIRFLOW_ML_GOLD_DAILY_REVENUE_PATH`
- `AIRFLOW_ML_MODEL_OUTPUT_DIR`
- `AIRFLOW_ML_PREDICTION_OUTPUT_FILE`
- `AIRFLOW_ML_TRAIN_EPOCHS`
- `AIRFLOW_ML_TRAIN_BATCH_SIZE`
- `AIRFLOW_ML_TRAIN_LEARNING_RATE`
- `AIRFLOW_ML_TRAIN_VALIDATION_RATIO`

Templates for configuration, and references for setup:

- [AWS setup](docs/aws-setup.md)
- [the dev env file](infra/aws/env/dev.env.example)
- [the prod env file](infra/aws/env/prod.env.example)
- [the Airflow env file](infra/airflow/config/airflow.env.example)

## Benchmarks

Run the ETL benchmarks on your machine with:

```bash
make benchmark-etl
```

Files produced:

- JSON: `perf/results/latest/etl-benchmark.json`
- A report in Markdown: `perf/results/latest/etl-benchmark.md`

[perf/README.md](perf/README.md) covers details and advanced options.

## ML with PyTorch

Dependencies for ML come first:

```bash
pip install -r requirements-ml.txt
```

Then train, and score, using Gold-layer sales data:

```bash
make ml-train
make ml-score
```

Guides in detail:

- [docs/ml-integration.md](docs/ml-integration.md)
- [models/README.md](models/README.md)

## Chaos drills and SLA

Commands for experiments:

```bash
make chaos-run CHAOS_EXPERIMENT=airflow_network_partition CHAOS_DRY_RUN=true
make chaos-run CHAOS_EXPERIMENT=spark_node_crash CHAOS_DURATION_SECONDS=45
```

An example in Gremlin mode:

```bash
make chaos-run \
  CHAOS_EXPERIMENT=airflow_network_partition \
  CHAOS_MODE=gremlin-http \
  CHAOS_GREMLIN_ENDPOINT=$GREMLIN_API_ENDPOINT \
  CHAOS_PAYLOAD_FILE=chaos/payloads/airflow_network_partition.gremlin.example.json
```

See also:

- [docs/chaos-engineering.md](docs/chaos-engineering.md)
- [infra/monitoring/SLOS.md](infra/monitoring/SLOS.md)

## Docs site on GitHub Pages

The source of the docs site is [docs-site/README.md](docs-site/README.md), and it is deployed by the workflow
[.github/workflows/pages.yml](.github/workflows/pages.yml).

The hosted site carries:

- diagrams of the architecture, backed by source files from Draw.io;
- references for scripts and APIs belonging to custom tooling for operations;
- a quickstart guide with screenshots as a visual walkthrough;
- support for a link to a live demo that is dynamic, for sample deployments on the AWS Free Tier.

Once this workflow has been pushed, turn on GitHub Pages in the settings of the repository and pick **GitHub Actions** as the source.

## Standards and CI

Standards for local development:

- Runtime: Python 3.11
- Formatter: `black`
- Linter: `ruff`
- Checks that must pass before a PR: `make format`, `make lint`, `make test`

The workflow for CI is [.github/workflows/ci.yml](.github/workflows/ci.yml).

CI runs these quality gates, in this order:

1. Pre-commit hooks
2. Linting
3. Validation of the dbt slim selection
4. Validation of the dbt governance contract
5. Validation of the Phase 3 policy artifacts
6. Unit tests
7. Integration tests
8. Generation of the ETL benchmark artifact (runtime, memory and throughput on sample data)

The guide to CI/CD in detail is [docs/ci-cd.md](docs/ci-cd.md).

## Security

Controls that are mandatory:

- Never commit secrets such as API keys, tokens, passwords, private certificates or `.env` secrets.
- Sensitive values belong in environment variables and in tooling for managing secrets.
- Policies for IAM and for access to data should follow least privilege and be scoped to an environment.

Practices that are also recommended:

- Encrypt data at rest; in the cloud, SSE-KMS is the better choice.
- Use TLS for every communication that moves between parts of the platform.
- Apply masking or tokenization to PII in layers downstream that serve data.

## Further reading

- Architecture of the platform: [docs/architecture.md](docs/architecture.md)
- Roadmap for how the platform evolves: [docs/platform-evolution.md](docs/platform-evolution.md)
- Automation of cost and performance: [docs/cost-performance.md](docs/cost-performance.md)
- Benchmarks: [perf/README.md](perf/README.md)
- Integration of ML with PyTorch: [docs/ml-integration.md](docs/ml-integration.md)
- Runbook for chaos engineering: [docs/chaos-engineering.md](docs/chaos-engineering.md)
- Docs site on GitHub Pages: [docs-site/README.md](docs-site/README.md)
- AWS: [docs/aws-setup.md](docs/aws-setup.md)
- Trino federation: [docs/federated-querying.md](docs/federated-querying.md)
- CI/CD gates: [docs/ci-cd.md](docs/ci-cd.md)
- Orchestration with Airflow: [infra/airflow/README.md](infra/airflow/README.md)
- Warehouse with dbt: [warehouse/dbt/README.md](warehouse/dbt/README.md)
- Stack for monitoring: [infra/monitoring/README.md](infra/monitoring/README.md)
- Checks with Soda: [quality/soda/README.md](quality/soda/README.md)
- Spark tuning: [spark/optimization/README.md](spark/optimization/README.md)
- Batch: [spark/batch/README.md](spark/batch/README.md)
- Streaming: [spark/streaming/README.md](spark/streaming/README.md)
- Dashboard app: [dashboard/README.md](dashboard/README.md)
