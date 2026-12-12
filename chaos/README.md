# Chaos experiments

Tooling for resilience drills that target Airflow and Spark lives here.

## Experiments available

- `airflow_network_partition`: cut an Airflow container off from its Docker network.
- `spark_node_crash`: kill the Spark container, then watch how jobs and orchestration recover.

## Script

- The runner is `chaos/run_experiment.py`.
- Execution reports in JSON land in `chaos/results/`.

## Drills with local Docker

A 60-second partition of the Airflow network:

```bash
python chaos/run_experiment.py \
  --experiment airflow_network_partition \
  --mode local-docker \
  --duration-seconds 60 \
  --target-container airflow-webserver \
  --docker-network sales-lakehouse_default
```

A 60-second crash of the Spark node:

```bash
python chaos/run_experiment.py \
  --experiment spark_node_crash \
  --mode local-docker \
  --duration-seconds 60
```

## Using Gremlin

Pass `--mode gremlin-http` to send experiments to an endpoint compatible with Gremlin.

Example of the Airflow partition:

```bash
python chaos/run_experiment.py \
  --experiment airflow_network_partition \
  --mode gremlin-http \
  --duration-seconds 120 \
  --target-container airflow-webserver \
  --gremlin-endpoint "$GREMLIN_API_ENDPOINT" \
  --payload-file chaos/payloads/airflow_network_partition.gremlin.example.json \
  --header "Authorization=Bearer $GREMLIN_API_TOKEN"
```

Example of the Spark crash:

```bash
python chaos/run_experiment.py \
  --experiment spark_node_crash \
  --mode gremlin-http \
  --duration-seconds 120 \
  --target-container spark \
  --gremlin-endpoint "$GREMLIN_API_ENDPOINT" \
  --payload-file chaos/payloads/spark_node_crash.gremlin.example.json \
  --header "Authorization=Bearer $GREMLIN_API_TOKEN"
```

Things to keep in mind:

- The payload files are only templates, and their schema may not match the real Gremlin API.
- Edit the template fields so they fit the contract of your own Gremlin account and API.
- Try `--dry-run` first, before running any real attack.
