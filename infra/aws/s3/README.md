# Structure of the S3 lake

The prefix layout suggested for a bucket:

```text
s3://<lakehouse-bucket>/
  bronze/
  silver/
  gold/
  _checkpoints/
  _quarantine/
```

What each layer is for:
- `bronze/` holds raw output from ingestion, append-only.
- `silver/` holds datasets that have been validated and conformed.
- `gold/` holds aggregates and marts ready for the business.

Placeholders for local use are included in this repository:
- `infra/aws/s3/bronze/`
- `infra/aws/s3/silver/`
- `infra/aws/s3/gold/`

For the lifecycle rules used in Phase 3 to optimize cost, see
[lifecycle/lakehouse-lifecycle-policy.example.json](lifecycle/lakehouse-lifecycle-policy.example.json).
