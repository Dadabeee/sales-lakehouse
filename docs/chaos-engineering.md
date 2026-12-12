# Runbook for chaos engineering

## Goal

Inject failures in a controlled way to check how well the orchestration and ETL workflows withstand them.

## Targets for SLA and SLO

- SLA on ETL availability: the scheduled batch ETL DAG runs are up **99.9% of each month**.
- SLO on batch ETL recovery: a job that fails recovers by itself and finishes within **30 minutes**.
- SLO on freshness: the lag of `fact_sales` stays at or under **30 minutes**.

What that means:

- At 99.9% uptime per month, the ETL may be unavailable for roughly 43.2 minutes in a month.
- The chaos experiments have to show that alerting and recovery work before that budget runs out.

## The experiments

1. `airflow_network_partition`
   - Fault injected: the Airflow container is cut off from the network.
   - What should happen: the DAG retries start and the alert callbacks are called.
2. `spark_node_crash`
   - Fault injected: the Spark container is killed in the middle of a workflow.
   - What should happen: orchestration retries, and restarting the Spark service brings the pipeline back.

## Running drills locally

Partitioning Airflow:

```bash
make chaos-airflow-partition CHAOS_DURATION_SECONDS=60 CHAOS_TARGET_CONTAINER=airflow-webserver
```

Crashing Spark:

```bash
make chaos-spark-crash CHAOS_DURATION_SECONDS=60
```

Dry run, nothing destructive:

```bash
make chaos-run CHAOS_EXPERIMENT=airflow_network_partition CHAOS_DRY_RUN=true
```

## With Gremlin

In environments that Gremlin manages, run in `gremlin-http` mode:

```bash
make chaos-run \
  CHAOS_EXPERIMENT=airflow_network_partition \
  CHAOS_MODE=gremlin-http \
  CHAOS_GREMLIN_ENDPOINT=$GREMLIN_API_ENDPOINT \
  CHAOS_PAYLOAD_FILE=chaos/payloads/airflow_network_partition.gremlin.example.json \
  CHAOS_TARGET_CONTAINER=airflow-webserver
```

Files involved:

- The script: [`chaos/run_experiment.py`](C:/Users/USER/sales-lakehouse/chaos/run_experiment.py)
- Templates for payloads:
  - [payload for Airflow](C:/Users/USER/sales-lakehouse/chaos/payloads/airflow_network_partition.gremlin.example.json)
  - [payload for Spark](C:/Users/USER/sales-lakehouse/chaos/payloads/spark_node_crash.gremlin.example.json)
- Reports of each run: `chaos/results/*.json`

## After an experiment

1. Check that the services recovered (`docker compose ps`, plus the health checks of Airflow and Spark).
2. Check that alerts were routed (webhook, SNS or Alertmanager).
3. Check that the part of the SLA budget used stays inside the monthly limit.
4. Write the ID of the experiment, the window of the fault and the notes on remediation into the operations log.
