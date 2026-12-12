# An analytics platform for retail loyalty

## The data architecture from end to end

### 1. Architecture at a glance

Here is the target architecture of a retail loyalty analytics platform running in the cloud, set in a fintech context. The design puts weight on scale, governance, security and reliable operations.

Principles it rests on:
- Data organised in layers (Bronze, Silver, Gold), each with a clear owner and boundary.
- Ingestion that favours streaming, with a matching batch path for reconciliation and backfills.
- Storage, compute and serving kept as separate responsibilities.
- Secure defaults: access controls with least privilege, and strong encryption.
- Operation that watches cost, through lifecycle rules, autoscaling and controls on workloads.

### 2. The architecture drawn in ASCII

```text
+---------------------+    +------------------------+    +-----------------------------+
| Source Systems      |    | Ingestion Layer        |    | Processing Layer            |
| POS, eCom, CRM,     |--->| Kafka (streaming)      |--->| PySpark Structured Streaming|
| Mobile App, Loyalty |    | Batch APIs/SFTP/Files  |    | PySpark Batch Jobs          |
+---------------------+    +------------------------+    +-----------------------------+
                                      |                                  |
                                      v                                  v
                           +----------------------+         +----------------------+
                           | S3 Data Lake Bronze  |-------> | S3 Data Lake Silver  |
                           | Raw, immutable,      |         | Cleansed, conformed, |
                           | schema-on-read       |         | validated            |
                           +----------------------+         +----------------------+
                                                                      |
                                                                      v
                                                           +----------------------+
                                                           | S3 Data Lake Gold    |
                                                           | Business-ready marts |
                                                           +----------------------+
                                                                      |
                                                                      v
                                                           +----------------------+
                                                           | Warehouse Layer      |
                                                           | Redshift (cloud)     |
                                                           | Postgres (local dev) |
                                                           | Star schema          |
                                                           +----------------------+
                                                                      |
                                                                      v
                                                           +----------------------+
                                                           | BI / Analytics Layer |
                                                           | Streamlit or React   |
                                                           | KPIs, cohort, churn  |
                                                           +----------------------+

+---------------------------------------------------------------------------------+
| CI/CD, Governance, Monitoring                                                   |
| GitHub Actions | Tests | Data Quality | Lineage | CloudWatch/Alerts | Audit Logs|
+---------------------------------------------------------------------------------+
```

### 3. How the layers are designed

#### 3.1 Ingestion (batch and streaming)

- Kafka topics take the event streams of high volume (events for earning, redeeming, transactions and engagement).
- Batch ingestion covers feeds from partners, dropped files, pulls from APIs and backfills of history.
- At the point of entry, contracts are validated so that schemas stay compatible.
- Records that are malformed go to quarantine or dead-letter datasets, where they are triaged under control.

#### 3.2 Processing (Spark batch and streaming)

- Normalisation and enrichment close to real time are done by PySpark Structured Streaming.
- Batch pipelines in PySpark do the heavy transformations, corrections that arrive late and rebuilds of history.
- Batch and streaming paths share the same transformation logic, so their metrics agree.
- Checks on data quality gate each promotion, from Bronze to Silver and from Silver to Gold.

#### 3.3 Storage (Bronze, Silver, Gold)

- Bronze: raw data, immutable and only appended to, traceable all the way back to its source.
- Silver: datasets that are standardised, deduplicated, validated and conformed.
- Gold: models, aggregates and marts per subject area, ready for the business and tuned for analytics.

#### 3.4 The data warehouse (star schema)

- In the cloud, Redshift is the analytical warehouse, giving scale and serving BI for the enterprise.
- Locally, Postgres serves light development and validation of semantic models.
- The star schema:
  - Facts: `fact_loyalty_txn`, `fact_redemption`, `fact_engagement`
  - Dimensions: `dim_customer` (SCD2), `dim_store`, `dim_product`, `dim_campaign`, `dim_date`

#### 3.5 BI and analytics

- Streamlit suits quick internal dashboards and analytics.
- React fits analytics applications facing outside users at production quality.
- BI objects read curated models from Gold or the warehouse through semantic definitions that are governed.

#### 3.6 CI/CD and monitoring

- GitHub Actions runs the pipelines that validate and deploy across environments.
- The gates in CI are linting, unit tests, integration tests and checks of schema compatibility.
- Monitoring of operations follows data freshness, lag in Kafka, the Spark SLA and how the warehouse performs.
- Alerts and audit logs, gathered in one place, back incident response and compliance.

### 4. Which technologies, and why

| Why | Technology | Role |
|---|---|---|
| Ingests events at high throughput, scales by partition, and can replay durably. | Kafka | Backbone for streaming |
| One distributed framework that transforms both batch and streaming data. | PySpark | Engine for processing |
| Object storage that is durable, cheap and scales out almost without limit. | AWS S3 | Storage for the data lake |
| Delta brings ACID transactions, enforced schemas and time travel; Parquet is the widely supported fallback. | Delta Lake (preferred) / Parquet (fallback) | Table format of the lake |
| Postgres for developing locally; Redshift for enterprise analytics in the cloud at scale. | Postgres (local) + Redshift (cloud) | Serving from the warehouse |
| Streamlit to deliver internally and fast; React for a rich analytics UX at product quality. | Streamlit or React | Interface for analytics |
| Works natively with Git workflows, and delivery pipelines are repeatable with policies enforced. | GitHub Actions | Orchestrating CI/CD |

### 5. How the data lake is designed

#### 5.1 Layout of folders

- `s3://retail-loyalty-lake/{env}/bronze/{domain}/{dataset}/ingest_date=YYYY-MM-DD/hour=HH/`
- `s3://retail-loyalty-lake/{env}/silver/{domain}/{entity}/event_date=YYYY-MM-DD/`
- `s3://retail-loyalty-lake/{env}/gold/{subject_area}/{mart}/snapshot_date=YYYY-MM-DD/`
- `s3://retail-loyalty-lake/{env}/_checkpoints/{pipeline}/`
- `s3://retail-loyalty-lake/{env}/_quarantine/{dataset}/`
- `s3://retail-loyalty-lake/{env}/_metadata/contracts/`

#### 5.2 How partitions are chosen

- Bronze is partitioned on `ingest_date`, `hour` and an identifier of the source.
- Silver uses `event_date` together with one analytical dimension of low cardinality (`program_id` or `region`, say).
- Gold uses the reporting date together with a dimension matching how that subject is accessed.
- After compaction, files should be between 128 MB and 512 MB, which balances throughput against query efficiency.

#### 5.3 Why these file formats

- Where it is available, Delta Lake gives ACID writes, solid upserts and merges, enforced schemas and the ability to roll back.
- Where no Delta runtime exists, Parquet is used, with explicit controls on metadata and careful management of schemas and versions.
- Compression by column cuts storage and makes query scans more efficient.

#### 5.4 How schemas evolve

- Schemas are governed by contracts first, at the source and at the edges of ingestion.
- Changes that only add (and stay backward compatible) are accepted automatically when that is safe.
- A breaking change needs versioned datasets or topics, and consumers migrate in phases.
- CI/CD enforces compatibility checks before anything is promoted to production.

### 6. How it scales

#### 6.1 Scaling out

- Kafka grows by adding partitions and brokers.
- Spark grows by autoscaling executors and isolating workloads according to how critical they are.
- S3 is elastic by design.
- Redshift grows through the size of nodes and concurrency scaling.

#### 6.2 Sizing partitions

- Partitions are designed so that pruning of queries is predictable and data is spread evenly.
- Compaction runs from time to time to undo the spread of small files.
- Keys with high cardinality that are skewed get salting or hash distribution.

#### 6.3 More than 100M records a day

- The capacity model aims to ingest over 100M records a day continuously, with room for bursts.
- Partitioned topics and parallel consumers keep the latency of streaming pipelines bounded.
- Processing incrementally, with merge or upsert patterns, avoids rewriting whole tables.
- Classes of SLA tell apart work that is near real time, hourly or daily.

### 7. How security is designed

#### 7.1 IAM with least privilege

- Roles are split by environment (`dev`, `stage`, `prod`) and by function (ingest, transform, serve).
- Permissions are scoped explicitly, and anything not allowed is denied by default.
- Consumers have no direct write access to the raw layers upstream.

#### 7.2 Encrypting data at rest

- S3 is encrypted with SSE-KMS.
- Redshift encryption is turned on, with controls over managed keys.
- Kafka clients, Spark connectors and BI access must all use encrypted transport (TLS).

#### 7.3 Managing secrets

- Secrets are kept in AWS Secrets Manager, under rotation policies.
- Code repositories, pipeline definitions and plain-text config artifacts hold no secrets.

#### 7.4 Masking PII

- Direct identifiers in Silver and Gold are tokenised or hashed irreversibly whenever full identity is not needed.
- Access to PII in clear text is limited to controlled zones and to service accounts that are audited.
- Controls at the column and row level apply on the serving paths of the warehouse and BI.

### 8. Watching the cost

#### 8.1 Cost of storage

- Cold data is moved by lifecycle policies out of the standard tiers into cheaper ones depending on its age and how it is accessed.
- Compression and compaction shrink the footprint and the cost of scans by compute downstream.
- Retention of Bronze is tuned for replay and compliance, without keeping it in hot storage forever.

#### 8.2 Controlling the cost of compute

- Workloads that are not production or not critical autoscale and shut down on a schedule.
- Batch pipelines that tolerate interruption run on spot capacity; critical streaming runs on demand.
- The warehouse applies query controls and workload management to cap costs that run away.

#### 8.3 How long logs are kept

- Logs of applications and operations: 30 days.
- Logs of pipelines and data quality: 90 days.
- Logs of security and audit: 365 days (or longer if a regulation demands it).
- Archived logs move to cheaper tiers of object storage.

### 9. Notes on implementing it

- The architecture covers what is delivered now and leaves room to grow into advanced cases like personalisation in real time and serving ML features.
- Governance of the platform ought to be made formal with data contracts, a registry of owners and playbooks for incidents.
- Promoting between environments ought to need automated validation, checks on lineage and readiness to roll back.
