# Automating cost and performance (Phase 3)

## What it covers

In Phase 3, controls on cost and performance are put into operation for:
- Compaction of lakehouse files
- Profiles that scale Spark adaptively
- Policies that isolate Redshift workloads
- Guardrails on S3 lifecycle and budget
- Governance of log retention

## 1. Automated compaction

The compaction job:
- [`compact_tables.py`](C:/Users/USER/sales-lakehouse/spark/optimization/compact_tables.py)
- Automated with Airflow: [`cost_performance_optimization.py`](C:/Users/USER/sales-lakehouse/infra/airflow/dags/cost_performance_optimization.py)

Locally:

```bash
make compact-lakehouse
```

How it behaves:
- Works on the Silver and Gold datasets.
- By default compacts only the newest partition, which keeps cost down.
- Can compact a whole dataset during maintenance windows.
- Plans around a target file size so that the overhead of small files shrinks.

## 2. Scaling Spark adaptively

The runtime profile module that is shared:
- [`performance.py`](C:/Users/USER/sales-lakehouse/spark/common/performance.py)

The policy to refer to:
- [`adaptive-scaling-policy.example.json`](C:/Users/USER/sales-lakehouse/infra/aws/spark/adaptive-scaling-policy.example.json)

Profiles available:
- `cost_saver`
- `balanced`
- `high_throughput`

Main overrides through the environment:
- `SPARK_WORKLOAD_PROFILE`
- `SPARK_MIN_EXECUTORS`
- `SPARK_INITIAL_EXECUTORS`
- `SPARK_MAX_EXECUTORS`
- `SPARK_SHUFFLE_PARTITIONS`

## 3. Policies for managing workloads

The WLM policy of Redshift:
- [`workload-management.example.json`](C:/Users/USER/sales-lakehouse/infra/aws/redshift/workload-management.example.json)

What it aims for:
- Keep critical BI apart from ETL and from ad-hoc work.
- Apply limits on concurrency per queue.
- Protect against runaway queries with query monitoring rules.

## 4. Guardrails on cost

The S3 lifecycle policy:
- [`lakehouse-lifecycle-policy.example.json`](C:/Users/USER/sales-lakehouse/infra/aws/s3/lifecycle/lakehouse-lifecycle-policy.example.json)

The budget policy:
- [`budget-alerts.example.json`](C:/Users/USER/sales-lakehouse/infra/aws/cost/budget-alerts.example.json)

The log retention policy:
- [`cloudwatch-log-retention.example.json`](C:/Users/USER/sales-lakehouse/infra/aws/cost/cloudwatch-log-retention.example.json)

## 5. Validating the policies

The validator:
- [`validate_phase3_policies.py`](C:/Users/USER/sales-lakehouse/scripts/validate_phase3_policies.py)

To run it:

```bash
make phase3-policy-validate
```

Gate in CI:
- [`.github/workflows/ci.yml`](C:/Users/USER/sales-lakehouse/.github/workflows/ci.yml)

That way, policy artifacts that are invalid never get to the promotion workflows.
