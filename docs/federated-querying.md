# Querying across sources with Trino

## Goal

Trino serves as a layer that federates queries over:

- Tables of the warehouse in local Postgres (catalog `warehouse`).
- The Gold outputs of Spark in object storage, local or S3 (catalog `lakehouse`).
- Snapshots of an external supplier API, landed in S3 as Parquet (also catalog `lakehouse`).

## What the local stack contains

These services are now part of `docker-compose.yml`:

- `warehouse` (`postgres:15`), which serves the star schema locally.
- `hive-metastore` (`apache/hive`), the metadata service behind the Hive catalog of Trino.
- `trino` (`trinodb/trino`), configured with two catalogs:
  - [`infra/trino/catalog/warehouse.properties`](C:/Users/USER/sales-lakehouse/infra/trino/catalog/warehouse.properties)
  - [`infra/trino/catalog/lakehouse.properties`](C:/Users/USER/sales-lakehouse/infra/trino/catalog/lakehouse.properties)

Starting the services:

```bash
docker compose up -d warehouse hive-metastore spark trino
```

Opening the CLI of Trino:

```bash
docker compose exec trino trino
```

On Windows:
- When `HOME` is undefined, define it before starting, so that the bind mount of `~/.aws` resolves properly (another option is to put an explicit path in place of `${HOME}/.aws` in `docker-compose.yml`).

## Registering the Gold outputs of Spark

Once Spark has written the parquet outputs under `data/lakehouse/gold/*`, execute these statements a single time in the CLI of Trino.

```sql
CREATE SCHEMA IF NOT EXISTS lakehouse.gold
WITH (location = 'local:///lakehouse/gold');

CREATE TABLE IF NOT EXISTS lakehouse.gold.daily_revenue_by_store (
    store_id VARCHAR,
    daily_revenue DOUBLE,
    units_sold BIGINT,
    transaction_count BIGINT,
    event_date DATE
)
WITH (
    external_location = 'local:///lakehouse/gold/daily_revenue_by_store',
    format = 'PARQUET',
    partitioned_by = ARRAY['event_date']
);

CREATE TABLE IF NOT EXISTS lakehouse.gold.top_10_products_by_day (
    product_id VARCHAR,
    "rank" INTEGER,
    daily_revenue DOUBLE,
    units_sold BIGINT,
    transaction_count BIGINT,
    event_date DATE
)
WITH (
    external_location = 'local:///lakehouse/gold/top_10_products_by_day',
    format = 'PARQUET',
    partitioned_by = ARRAY['event_date']
);

CREATE TABLE IF NOT EXISTS lakehouse.gold.customer_lifetime_value (
    customer_id VARCHAR,
    lifetime_value DOUBLE,
    transaction_count BIGINT,
    first_purchase_ts_utc TIMESTAMP,
    last_purchase_ts_utc TIMESTAMP,
    snapshot_date DATE
)
WITH (
    external_location = 'local:///lakehouse/gold/customer_lifetime_value',
    format = 'PARQUET',
    partitioned_by = ARRAY['snapshot_date']
);
```

## Registering the snapshots of the external supplier API

If the responses of the supplier API land in S3 as snapshots in Parquet (the pattern we recommend), Trino can register them like this:

```sql
CREATE SCHEMA IF NOT EXISTS lakehouse.external
WITH (location = 's3://retail-supplier-api-us-east-1/snapshots');

CREATE TABLE IF NOT EXISTS lakehouse.external.supplier_product_snapshot (
    supplier_id VARCHAR,
    supplier_name VARCHAR,
    product_id VARCHAR,
    list_price DOUBLE,
    available_units BIGINT,
    snapshot_ts TIMESTAMP,
    snapshot_date DATE
)
WITH (
    external_location = 's3://retail-supplier-api-us-east-1/snapshots/supplier_product_snapshot',
    format = 'PARQUET',
    partitioned_by = ARRAY['snapshot_date']
);
```

## Examples of federated queries

Gold (Parquet from Spark) joined with the warehouse (Postgres):

```sql
SELECT
    d.full_date AS event_date,
    ds.region,
    SUM(fs.revenue) AS warehouse_revenue,
    SUM(g.daily_revenue) AS gold_revenue
FROM warehouse.warehouse.fact_sales fs
JOIN warehouse.warehouse.dim_time d
    ON fs.time_sk = d.time_sk
JOIN warehouse.warehouse.dim_store ds
    ON fs.store_sk = ds.store_sk
JOIN lakehouse.gold.daily_revenue_by_store g
    ON g.event_date = d.full_date
   AND g.store_id = ds.store_id
GROUP BY 1, 2
ORDER BY 1 DESC, 2;
```

Snapshots of the supplier API (Parquet in S3) joined with Gold (Parquet from Spark):

```sql
SELECT
    t.event_date,
    t.product_id,
    t."rank",
    t.daily_revenue,
    s.supplier_name,
    s.list_price,
    s.available_units
FROM lakehouse.gold.top_10_products_by_day t
JOIN lakehouse.external.supplier_product_snapshot s
    ON s.product_id = t.product_id
   AND s.snapshot_date = t.event_date
ORDER BY t.event_date DESC, t."rank";
```

Federating three sources (warehouse, Gold and the supplier API):

```sql
SELECT
    d.full_date AS event_date,
    dp.product_id,
    SUM(fs.quantity) AS units_sold,
    ROUND(AVG(s.list_price), 2) AS avg_supplier_list_price,
    SUM(fs.revenue) AS warehouse_revenue
FROM warehouse.warehouse.fact_sales fs
JOIN warehouse.warehouse.dim_time d
    ON fs.time_sk = d.time_sk
JOIN warehouse.warehouse.dim_product dp
    ON fs.product_sk = dp.product_sk
JOIN lakehouse.external.supplier_product_snapshot s
    ON s.product_id = dp.product_id
   AND s.snapshot_date = d.full_date
GROUP BY 1, 2
ORDER BY event_date DESC, warehouse_revenue DESC
LIMIT 50;
```

## Patterns for several regions and hybrid setups

- Each further AWS region gets its own catalog file in Trino (`lakehouse_us_west_2.properties`, say) containing `s3.region=us-west-2`.
- Data that is hybrid or on premises can be mounted into the Trino container from local or NFS storage, then registered in its own schema with external locations using `local://`.
