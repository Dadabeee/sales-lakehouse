# Support for AWS infrastructure

## What is here

Bootstrap artifacts specific to AWS, covering:

- the folder layout of the S3 lake
- examples of IAM policies with least privilege
- configuration of the runtime based on the environment, with no credentials hardcoded
- templates for Phase 3 policies on cost and performance

## Files

- Layout of S3: [s3/README.md](s3/README.md)
- An example IAM policy: [iam/lakehouse-s3-access-policy.dev.json](iam/lakehouse-s3-access-policy.dev.json)
- Examples of env configuration:
  - [env/dev.env.example](env/dev.env.example)
  - [env/prod.env.example](env/prod.env.example)
- Helper for runtime config: [runtime_config.py](runtime_config.py)
- Policy for adaptive scaling: [spark/adaptive-scaling-policy.example.json](spark/adaptive-scaling-policy.example.json)
- Policy for Redshift WLM: [redshift/workload-management.example.json](redshift/workload-management.example.json)
- Policy for S3 lifecycle: [s3/lifecycle/lakehouse-lifecycle-policy.example.json](s3/lifecycle/lakehouse-lifecycle-policy.example.json)
- Policy for budgets: [cost/budget-alerts.example.json](cost/budget-alerts.example.json)
- Policy for log retention: [cost/cloudwatch-log-retention.example.json](cost/cloudwatch-log-retention.example.json)

The env templates for Phase 3 also carry settings for the Spark workload profile and default sizes for compaction.
