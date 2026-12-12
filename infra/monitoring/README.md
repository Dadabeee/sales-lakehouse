# Stack for monitoring and observability

The baseline for observability is unified, and made up of:

- CloudWatch, for infrastructure and ingestion of logs
- Prometheus, Alertmanager and Grafana, for metrics, dashboards and rules for alerts
- OpenLineage with Marquez, for lineage of data

## The local stack

The compose file is [docker-compose.monitoring.yml](docker-compose.monitoring.yml).

To start it:

```bash
docker compose -f infra/monitoring/docker-compose.monitoring.yml up -d
```

Make targets do the same job:

```bash
make monitoring-up
make monitoring-down
```

## Assets for configuration

- Scrape jobs and alert rules for Prometheus:
  - [prometheus.yml](prometheus/prometheus.yml)
  - [alerts.yml](prometheus/alerts.yml)
  - [slo-alerts.yml](prometheus/slo-alerts.yml)
- Routing in Alertmanager:
  - [alertmanager.yml](alertmanager/alertmanager.yml)
- Provisioning and the dashboard in Grafana:
  - [datasources.yml](grafana/provisioning/datasources/datasources.yml)
  - [dashboards.yml](grafana/provisioning/dashboards/dashboards.yml)
  - [lakehouse-overview.json](grafana/dashboards/lakehouse-overview.json)
- Configuration of OpenLineage:
  - [airflow_openlineage.yaml](openlineage/airflow_openlineage.yaml)
  - [spark-openlineage.conf](openlineage/spark-openlineage.conf)
- Configuration of the CloudWatch agent:
  - [agent-config.json](cloudwatch/agent-config.json)

## How alerts are routed

- Rules in Prometheus define alerts for infrastructure and the platform, and SLO alerts on freshness, latency, quality
  and cost.
- Every alert from Prometheus is routed by Alertmanager to the receivers that are configured.
- Swap the default webhook endpoint in `infra/monitoring/alertmanager/alertmanager.yml` for your own router of incidents.
- Callbacks for failures and SLA in Airflow use `AIRFLOW_ALERT_WEBHOOK_URL`.
- Failures in Soda quality go to `SODA_ALERT_WEBHOOK_URL`, to `SODA_ALERT_SNS_TOPIC_ARN`, or to both.
- The definitions of SLOs are written up in [SLOS.md](SLOS.md).

## What the exporters cover

- The endpoint for Airflow metrics (the `airflow-metrics` scrape job)
- The endpoint for Spark executor metrics (the `spark-metrics` scrape job)
- An exporter for Kafka (the `kafka-exporter` service)
- An exporter for the warehouse's Postgres (the `warehouse-exporter` service)

Settings in the environment:
- `KAFKA_EXPORTER_SERVER` (defaults to `kafka:9092`)
- `WAREHOUSE_EXPORTER_DSN` (the Postgres DSN for the exporter of the warehouse)
