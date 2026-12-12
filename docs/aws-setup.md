# Setting up on AWS

## 1. How the lake is laid out in S3

The recommendation is a separate bucket for each environment, with a prefix spelled out for every layer:

```text
s3://retail-loyalty-lakehouse-<env>/
  bronze/
  silver/
  gold/
  _checkpoints/
  _quarantine/
```

What each layer is for:
- `bronze/`: the raw outputs of ingestion, only ever appended to.
- `silver/`: datasets that are validated and standardised.
- `gold/`: aggregates and marts that the business can use directly.

## 2. A sample IAM policy with least privilege

The policy to start from:
- [`lakehouse-s3-access-policy.dev.json`](C:/Users/USER/sales-lakehouse/infra/aws/iam/lakehouse-s3-access-policy.dev.json)

What sets the policy apart:
- Only S3 actions that are listed by name (`s3:ListBucket`, `s3:GetObject`, `s3:PutObject` and so on).
- Only resources naming the bucket and the prefixes.
- No `Action: "*"`.
- No `Resource: "*"`.

## 3. Configuration per environment

Treat the environment files as templates:
- [`dev.env.example`](C:/Users/USER/sales-lakehouse/infra/aws/env/dev.env.example)
- [`prod.env.example`](C:/Users/USER/sales-lakehouse/infra/aws/env/prod.env.example)

Rules of thumb:
- Put only settings that are not secret into env files (region, bucket, prefixes, profile).
- Access keys and secret values must never be committed.
- Each environment gets its own AWS profile and its own buckets.
- Configure the Spark workload profile for each environment (`SPARK_WORKLOAD_PROFILE`, limits on executors).

A helper used at runtime:
- [`runtime_config.py`](C:/Users/USER/sales-lakehouse/infra/aws/runtime_config.py)

It reads configuration from the environment and opens boto3 sessions through the **default AWS credential chain**.

## 4. Credentials for AWS (the default chain)

Pick one of these, listed from highest precedence to lowest:
1. Environment variables that your runtime injects securely.
2. The shared credentials and config files (`~/.aws/credentials`, `~/.aws/config`).
3. An IAM role attached to the workload on EC2, ECS or EKS.

Static credentials must not appear in code or be committed in any file.

## 5. Docker for the Spark jobs

Files involved:
- The Docker image for Spark: [`Dockerfile.spark`](C:/Users/USER/sales-lakehouse/Dockerfile.spark)
- The stack for local development: [`docker-compose.yml`](C:/Users/USER/sales-lakehouse/docker-compose.yml)
- The dependencies of Spark: [`requirements-spark.txt`](C:/Users/USER/sales-lakehouse/requirements-spark.txt)

Starting the local stack:

```bash
docker compose up -d --build
```

Running a command in the Spark container:

```bash
docker compose exec spark python spark/batch/run_pipeline.py --help
```

Remarks:
- Compose mounts `~/.aws` read-only inside the container, at `/root/.aws`.
- On Windows you may have to set `HOME` before starting compose, or change the bind path.

## 6. Keeping costs down

- Rely on S3 lifecycle policies:
  - Move older Bronze data to storage classes that cost less.
  - Leave Gold in standard storage while analytics are actively using it.
- Compact the small files in Silver and Gold so that queries scan less and cost less.
- Give checkpoints and quarantined data a retention window.
- Size Spark clusters to the work, and lean on autoscaling for batch jobs.
- Make every major query prune partitions by date.

Templates for the Phase 3 policies:
- Lifecycle of S3: [`lakehouse-lifecycle-policy.example.json`](C:/Users/USER/sales-lakehouse/infra/aws/s3/lifecycle/lakehouse-lifecycle-policy.example.json)
- Adaptive scaling of Spark: [`adaptive-scaling-policy.example.json`](C:/Users/USER/sales-lakehouse/infra/aws/spark/adaptive-scaling-policy.example.json)
- Workload management in Redshift: [`workload-management.example.json`](C:/Users/USER/sales-lakehouse/infra/aws/redshift/workload-management.example.json)
- Alerts on budget: [`budget-alerts.example.json`](C:/Users/USER/sales-lakehouse/infra/aws/cost/budget-alerts.example.json)
- Retention of logs: [`cloudwatch-log-retention.example.json`](C:/Users/USER/sales-lakehouse/infra/aws/cost/cloudwatch-log-retention.example.json)

Commands that validate and automate:

```bash
make phase3-policy-validate
make compact-lakehouse
```

## 7. Good security practice

- Give every workload role IAM with the least privilege it needs.
- Turn on encryption at rest for buckets (SSE-KMS is preferred).
- Require TLS in transit from every client.
- Where it is required, turn on versioning and access logging for S3 buckets.
- Manage secrets centrally (AWS Secrets Manager or the SSM Parameter Store).
- Audit IAM policies on a regular basis, and rotate credentials.
- Mask or tokenise PII before it reaches the Gold serving layers.

## 8. The rule for secrets

Secrets are never hardcoded into:
- source code
- env files that are committed
- Dockerfiles
- definitions of CI pipelines

They are always injected at runtime by an approved service for managing secrets.
