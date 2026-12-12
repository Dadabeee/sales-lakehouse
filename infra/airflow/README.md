# Orchestration with Airflow

Airflow DAGs that orchestrate production workflows are in this directory.

## The DAGs

- [batch_etl_orchestration.py](dags/batch_etl_orchestration.py)
  - Runs the daily batch, aware of datasets, and is triggered when the raw Bronze dataset is updated
  - Uses operators native to providers (`SparkSubmitOperator`, sensors, `BashOperator`)
  - Checks dependencies before the ETL runs
  - Sends notifications through a callback when an SLA is missed
  - Has a task to validate Gold output, and one that scans data quality
  - Publishes metadata of the run (`all_done`) so success and failure paths can both be audited

- [batch_etl_backfill.py](dags/batch_etl_backfill.py)
  - A workflow for manual backfills, kept apart from the daily DAG
  - Validates the range of dates and bounds the windows of a backfill
  - Triggers runs of the daily DAG dynamically, one for each ingestion date
  - Publishes metadata of the backfill run for auditing

- [environment_promotion_workflow.py](dags/environment_promotion_workflow.py)
  - A controlled workflow for promotion from `dev` to `stage` to `prod`
  - A check on artifacts of dependencies
  - A gate that builds dbt, within the scope of the governance selector
  - A gate on dbt source freshness
  - A gate that generates artifacts of dbt docs and lineage
  - A gate that scans quality with Soda
  - Publishing of a promotion record

- [cost_performance_optimization.py](dags/cost_performance_optimization.py)
  - A run of Phase 3 optimization that is aware of datasets
  - A gate that validates policy artifacts
  - Compaction in Spark, run through native provider operators
  - Publishing of the run's metadata

- [ml_sales_retraining.py](dags/ml_sales_retraining.py)
  - Retrains the model, aware of datasets, when the daily revenue in Gold is updated
  - Trains the PyTorch sales model on outputs from the Gold layer
  - Scores automatically after retraining
  - Publishes metadata of the run so ML can be audited

Callbacks that are shared:
- [notifications.py](dags/common/notifications.py)
- [run_metadata.py](dags/common/run_metadata.py)

## Environment variables that matter

- `AIRFLOW_REPO_ROOT`
- `AIRFLOW_PYTHON_BIN`
- `AIRFLOW_DBT_SELECTOR`
- `AIRFLOW_OUTPUT_BASE_PATH`
- `AIRFLOW_RAW_INPUT_PATH_TEMPLATE`
- `AIRFLOW_DATASET_RAW_TRANSACTIONS`
- `AIRFLOW_DATASET_GOLD_DAILY_REVENUE`
- `AIRFLOW_DATASET_GOLD_TOP_PRODUCTS`
- `AIRFLOW_DATASET_GOLD_CUSTOMER_LTV`
- `AIRFLOW_DATASET_ML_SALES_MODEL`
- `AIRFLOW_PROMOTION_ARTIFACT_TEMPLATE`
- `AIRFLOW_PROMOTION_RECORD_TEMPLATE`
- `AIRFLOW_COMPACTION_DATASETS`
- `AIRFLOW_COMPACTION_TARGET_FILE_SIZE_MB`
- `AIRFLOW_BACKFILL_MAX_DAYS`
- `SPARK_WORKLOAD_PROFILE`
- `AIRFLOW_RUN_METADATA_PATH_TEMPLATE`
- `AIRFLOW_ALERT_WEBHOOK_URL`
- `AIRFLOW_ALERT_SNS_TOPIC_ARN`
- `OPENLINEAGE_ENABLED`
- `OPENLINEAGE_URL`
- `OPENLINEAGE_NAMESPACE`
- `DEPLOYMENT_GIT_SHA`
- `DEPLOYMENT_RELEASE_VERSION`
- `AIRFLOW_ML_GOLD_DAILY_REVENUE_PATH`
- `AIRFLOW_ML_MODEL_OUTPUT_DIR`
- `AIRFLOW_ML_PREDICTION_OUTPUT_FILE`
- `AIRFLOW_ML_TRAIN_EPOCHS`
- `AIRFLOW_ML_TRAIN_BATCH_SIZE`
- `AIRFLOW_ML_TRAIN_LEARNING_RATE`
- `AIRFLOW_ML_TRAIN_VALIDATION_RATIO`

The template for the environment is [airflow.env.example](config/airflow.env.example).

## Validating locally

To check the syntax of the DAGs:

```bash
make airflow-dag-validate
```

## Hooks for chaos drills

Local chaos experiments can show how Airflow holds up when the network is partitioned:

```bash
make chaos-airflow-partition CHAOS_DURATION_SECONDS=60 CHAOS_TARGET_CONTAINER=airflow-webserver
```

What should happen:

- tasks of a DAG that are running fail or retry, following the retry policy of the DAG,
- callbacks for alerts send notifications by webhook or SNS,
- recovery finishes inside the window of the ETL recovery SLO, which is 30 minutes.

See also [docs/chaos-engineering.md](../../docs/chaos-engineering.md).

## Remarks

- Environment drives these DAGs on purpose, so no credentials are hardcoded.
- When webhook or SNS is configured, the alert callback routes to it, or to both.
- Records of run metadata can go to local storage or to paths starting with `s3://`.
