# Service level objectives for the lakehouse

## Availability (SLA)

- Target: per calendar month, the ETL batch jobs are up at least 99.9% of the time.
- Covers: the ETL jobs that Airflow schedules (`batch_etl_orchestration`).
- Downtime allowed in a month: 43.2 minutes.
- Metric to use: `lakehouse_etl_job_availability_ratio`.
- Alert to use: `ETLAvailabilitySLABreached`.

## Freshness

- Target: `fact_sales` lags by 30 minutes at most.
- Metric: `lakehouse_data_freshness_timestamp_seconds{dataset="fact_sales"}`.
- Alert: `DataFreshnessSLOBreached`.

## Latency

- Target: pipeline latency at P95 stays at or under 5 minutes.
- Metric: `lakehouse_pipeline_latency_seconds_bucket`.
- Alert: `PipelineLatencySLOBreached`.

## Quality

- Target: no critical failure of data quality within any rolling 15-minute window.
- Metric: `lakehouse_data_quality_failures_total`.
- Alert: `DataQualitySLOBreached`.

## Cost

- Target: the ratio of budget used stays at or under 0.85.
- Metric: `lakehouse_cost_budget_utilization_ratio`.
- Alert: `CostBudgetSLOBreached`.

## Remarks

- The SLO alert rules live in [`slo-alerts.yml`](C:/Users/USER/sales-lakehouse/infra/monitoring/prometheus/slo-alerts.yml).
- Orchestration, quality and cost telemetry pipelines are expected to push these metrics to Prometheus.
