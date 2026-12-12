# How the platform evolves: orchestration, modelling and observability

## Goal

Make the platform readier for production by adding orchestration under control, discipline in transformations, observability in one place, and alerts on data quality that are spelled out.

## Roadmap of delivery

### Phase 1: baseline of orchestration, run metadata and alerting

In scope:
- Batch orchestration managed by Airflow, with retries, backfills, checks on dependencies and SLA callbacks.
- A workflow that promotes between environments, moving `dev -> stage -> prod` under control.
- Capturing and publishing run metadata, so that promotions can be traced and executions audited.
- A baseline of alerts using Airflow callbacks, alert rules in Prometheus and routing to webhooks.

Done when:
- An auditable record exists for each batch run in production.
- A failed gate (dependency, dbt or quality scan) blocks promotion.
- Failures that on-call can act on reach them inside the SLA windows.

### Phase 2: a dbt layer for semantics and tests, with controls on lineage and governance

In scope:
- Ownership in dbt of the staging, mart and metric-serving layers.
- Tests under contract for referential integrity, freshness, uniqueness and sane metrics.
- Consistent semantics, through documented models and generated lineage artifacts.
- Controls of governance: isolated environments, gates for review, and discipline in deployments.

Done when:
- The logic of the warehouse sits in dbt, and runs can be reproduced in each environment.
- Each release generates and publishes lineage and docs.
- CI/CD and the promotion workflows can enforce the checks of data governance.

### Phase 3: automating cost and performance (compaction, adaptive scaling, workload policies)

In scope:
- Automatic compaction of files, and optimised layout, for the Gold and Silver datasets.
- Policies that scale compute adaptively for Spark and for the warehouse.
- Policies for managing workloads that isolate queries, limit concurrency and protect spending.
- Guardrails on cost from usage telemetry, retention policies and thresholds for budget alerts.

Done when:
- Regressions caused by small files or skew are fixed automatically on a schedule.
- Compute follows demand while variance in SLA and spending stays bounded.
- Workload policies stop noisy neighbours and the cost of runaway queries.

### Phase 4: chaos engineering and validating the SLA

In scope:
- Injecting failures under control into the orchestration and compute tiers.
- Experiment templates that work with Gremlin, for network and crash scenarios.
- Verifying explicitly the SLA on ETL availability and the windows for recovery.

Done when:
- Chaos drills run every quarter and are logged.
- The standing of the 99.9% ETL availability SLA is measured and reported.
- The recovery workflows are proven under partition and crash scenarios.

### Phase 5: putting ML into operation (retraining PyTorch on Gold data)

In scope:
- Training a baseline PyTorch model from the marts of the Gold layer.
- An Airflow DAG for retraining driven by datasets, plus a workflow for scoring.
- Publishing model artifacts and tracking metrics for each retraining run.

Done when:
- Retraining runs automatically whenever the Gold dataset is updated.
- Each run versions its model artifacts and training metrics.
- The operational runbook contains ML commands, local and orchestrated, that can be reproduced.

## 1. Orchestrating with Airflow

Files:
- [`batch_etl_orchestration.py`](C:/Users/USER/sales-lakehouse/infra/airflow/dags/batch_etl_orchestration.py)
- [`environment_promotion_workflow.py`](C:/Users/USER/sales-lakehouse/infra/airflow/dags/environment_promotion_workflow.py)
- [`run_metadata.py`](C:/Users/USER/sales-lakehouse/infra/airflow/dags/common/run_metadata.py)

What is in place:
- The daily batch ETL is scheduled from datasets, using the `Dataset` dependencies of Airflow.
- Operators native to the providers handle orchestration (Spark submit, sensors, Bash).
- Upstream dependencies are checked before any compute runs.
- A webhook callback sends notices of missed SLAs and of failed tasks.
- Backfills have their own DAG, apart from the daily orchestration, with limits on the range of dates.
- The promotion workflow has gates that enforce the order of environments (`dev -> stage -> prod`).
- To promote, the gates need dbt governance contracts, freshness and snapshots on both source and target, and the Soda quality checks.
- Batch and promotion DAG runs both publish run metadata, whether they succeed or fail.

## 2. The warehouse layer in dbt

Files:
- [`dbt_project.yml`](C:/Users/USER/sales-lakehouse/warehouse/dbt/dbt_project.yml)
- [`models`](C:/Users/USER/sales-lakehouse/warehouse/dbt/models)
- [`semantic_models.yml`](C:/Users/USER/sales-lakehouse/warehouse/dbt/models/semantic/semantic_models.yml)
- [`exposures.yml`](C:/Users/USER/sales-lakehouse/warehouse/dbt/models/exposures.yml)
- [`selectors.yml`](C:/Users/USER/sales-lakehouse/warehouse/dbt/selectors.yml)
- [`validate_dbt_governance.py`](C:/Users/USER/sales-lakehouse/scripts/validate_dbt_governance.py)

What is in place:
- Models that normalise staging (`stg_*`), and marts in a star schema (`dim_*`, `fact_sales`).
- Snapshots of customer history as SCD2 (`snp_dim_customer_history`), plus a curated mart `dim_customer_scd2`.
- Models serving the metrics for executive analytics.
- Contracts on semantic models, and metrics that can be reused, for governed consumption downstream.
- Automatic tests of uniqueness, referential integrity, freshness, accepted values and sane measures.
- Lineage of exposures, mapping marts to the assets of the executive dashboard.
- A governance scope defined by a selector (`phase2_governed_models`) so promotion stays controlled.
- In CI, the governance contracts are validated for semantic assets, exposures and tags, and for the metadata on who owns each model.
- A slim CI selection that knows the state (`state:modified+`), so dbt validation is targeted.
- Targets per environment, for disciplined deployments and controlled promotion.

## 3. One stack for monitoring

Files:
- [`docker-compose.monitoring.yml`](C:/Users/USER/sales-lakehouse/infra/monitoring/docker-compose.monitoring.yml)
- [`prometheus.yml`](C:/Users/USER/sales-lakehouse/infra/monitoring/prometheus/prometheus.yml)
- [`alerts.yml`](C:/Users/USER/sales-lakehouse/infra/monitoring/prometheus/alerts.yml)

What is in place:
- The CloudWatch agent is configured for the logs of infrastructure and pipelines.
- Prometheus scrapes and applies alert rules covering the health of the platform.
- Alertmanager routes alerts so they fan out from one place.
- Exporters cover the telemetry of Kafka and of the warehouse Postgres.
- SLO alerts for the objectives on freshness, latency, quality and cost.
- Dashboards and data sources are provisioned in Grafana.
- OpenLineage is configured to export lineage from Airflow and Spark to Marquez.

## 4. Observing data quality

Files:
- [`gold_quality.yml`](C:/Users/USER/sales-lakehouse/quality/soda/checks/gold_quality.yml)
- [`run_soda_scan.py`](C:/Users/USER/sales-lakehouse/scripts/run_soda_scan.py)

What is in place:
- Soda checks the integrity of the facts and dimensions in Gold.
- Scans run as part of the pipeline (in Airflow, and via a local Make target).
- Alerts are routed to a webhook and, optionally, an SNS topic.
- A breach of quality makes the run fail fast.

## 5. Commands for operating

```bash
make airflow-dag-validate
make dbt-build DBT_TARGET=dev
make phase3-policy-validate
make compact-lakehouse
make soda-scan TARGET_ENV=dev
make monitoring-up
```

## 6. How promotion is controlled

1. Ingestion and ETL run in the source environment.
2. The dbt build and tests must pass in the target environment.
3. The Soda quality scan must pass in the target environment.
4. An artifact recording the promotion is published, carrying a timestamp and the release version.

## 7. Automating cost and performance (Phase 3)

Files:
- [`compact_tables.py`](C:/Users/USER/sales-lakehouse/spark/optimization/compact_tables.py)
- [`performance.py`](C:/Users/USER/sales-lakehouse/spark/common/performance.py)
- [`cost_performance_optimization.py`](C:/Users/USER/sales-lakehouse/infra/airflow/dags/cost_performance_optimization.py)
- [`adaptive-scaling-policy.example.json`](C:/Users/USER/sales-lakehouse/infra/aws/spark/adaptive-scaling-policy.example.json)
- [`workload-management.example.json`](C:/Users/USER/sales-lakehouse/infra/aws/redshift/workload-management.example.json)
- [`lakehouse-lifecycle-policy.example.json`](C:/Users/USER/sales-lakehouse/infra/aws/s3/lifecycle/lakehouse-lifecycle-policy.example.json)
- [`budget-alerts.example.json`](C:/Users/USER/sales-lakehouse/infra/aws/cost/budget-alerts.example.json)
- [`validate_phase3_policies.py`](C:/Users/USER/sales-lakehouse/scripts/validate_phase3_policies.py)

What is in place:
- A workflow compacts Silver and Gold automatically, cutting the waste of small files.
- Profiles for scaling Spark adaptively (`cost_saver`, `balanced`, `high_throughput`), which the environment can override.
- Templates for Redshift workload policy covering isolated queues, limits on concurrency and handling of runaway queries.
- Templates for S3 lifecycle that tier storage and enforce retention for Bronze, Silver and Gold.
- Templates for budgets and log retention, guarded by validation in CI.
- An optimisation DAG scheduled by Airflow that validates policies, runs compaction and publishes run metadata.
