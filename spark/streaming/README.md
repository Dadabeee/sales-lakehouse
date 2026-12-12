# Spark Structured Streaming: from transactions to Gold

## Summary

Retail transactions are consumed by this application from the Kafka topic `transactions`. It validates them and parses
the JSON with a schema that is explicit, aggregates revenue over windows, and writes outputs to Gold, using Delta Lake
when it is available and Parquet as a fallback.

Outputs that are implemented:
- revenue in tumbling windows of 5 minutes, by `store_id`
- revenue in sliding windows of 1 hour, by `channel`
- a stream for quarantine, holding records that are malformed or invalid

## Running it

### 1. Prerequisites

- Apache Spark 3.x, with support for the Kafka source:
  - `org.apache.spark:spark-sql-kafka-0-10_2.12:<spark_version>`
- A Kafka cluster that Spark can reach
- Delta support, which is optional but preferred:
  - `io.delta:delta-spark_2.12:<delta_version>`
  - Configs for Spark SQL:
    - `spark.sql.extensions=io.delta.sql.DeltaSparkSessionExtension`
    - `spark.sql.catalog.spark_catalog=org.apache.spark.sql.delta.catalog.DeltaCatalog`

### 2. A command as an example (Delta preferred)

```bash
spark-submit \
  --packages org.apache.spark:spark-sql-kafka-0-10_2.12:3.5.1,io.delta:delta-spark_2.12:3.2.0 \
  --conf spark.sql.extensions=io.delta.sql.DeltaSparkSessionExtension \
  --conf spark.sql.catalog.spark_catalog=org.apache.spark.sql.delta.catalog.DeltaCatalog \
  spark/streaming/app.py \
  --kafka-bootstrap-servers localhost:9092 \
  --kafka-topic transactions \
  --output-format auto \
  --checkpoint-root s3://retail-loyalty-lake/dev/checkpoints/transactions_streaming \
  --gold-root s3://retail-loyalty-lake/dev/gold
```

### 3. A command as an example (environments with Parquet only)

```bash
spark-submit \
  --packages org.apache.spark:spark-sql-kafka-0-10_2.12:3.5.1 \
  spark/streaming/app.py \
  --kafka-bootstrap-servers localhost:9092 \
  --kafka-topic transactions \
  --output-format parquet \
  --checkpoint-root data/checkpoints/transactions_streaming \
  --gold-root data/gold
```

### 4. Paths of the main outputs

- `.../gold/store_revenue_5m`
- `.../gold/channel_revenue_1h_sliding`
- `.../gold/quarantine/transactions_malformed`

## How faults are tolerated

- Each query gets its own checkpoint from Spark Structured Streaming, under `--checkpoint-root`.
- After a restart, a query picks up from the offsets and state that it checkpointed.
- Offsets of the Kafka source live in the checkpoint metadata of Spark, and nothing is externalized by hand.
- Writes to the sink are atomic at the boundary of each micro-batch.
- In Delta mode, commits that are transactional give exactly-once behavior at the sink, and it is strong.
- In the mode with a Parquet file sink, the checkpoint of Spark and its commit protocol stop file commits from being
  duplicated for any micro-batch that has completed.
- Malformed JSON does not bring the stream down; such records are set apart in the quarantine output.

## Strategy for watermarks

- A watermark is applied to `event_time`, parsed from `ts_utc`, and it is set by `--watermark-delay` (the default is
  `30 minutes`).
- What the watermark is for:
  - limiting how much state window aggregations hold
  - accepting data that arrives late, up to the threshold configured
  - finalizing the output of a window in append mode once the watermark has passed the end of that window
- Both the 5-minute tumbling windows by store and the 1-hour sliding windows by channel use the same watermark on event
  time.
- A record that arrives later than the threshold of the watermark is left out of updates to windows. Perfect
  completeness is traded away for state and latency that can be predicted.

## Notes on operations

- `SIGINT` and `SIGTERM` are handled for a graceful shutdown: running queries are stopped cleanly before the Spark
  session shuts down.
- Give each environment and each instance of the application its own paths for checkpoints.
- To scale up for production, tune:
  - `--max-offsets-per-trigger`
  - shuffle partitions in Spark
  - partitions of the Kafka topic
  - policies for autoscaling the cluster

The controls for adaptive scaling in Phase 3 are supported by environment variables for the shared profile:
- `SPARK_WORKLOAD_PROFILE=cost_saver|balanced|high_throughput`
- `SPARK_MIN_EXECUTORS`
- `SPARK_INITIAL_EXECUTORS`
- `SPARK_MAX_EXECUTORS`
- `SPARK_SHUFFLE_PARTITIONS`
