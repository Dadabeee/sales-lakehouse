# Star schema for the warehouse (Postgres)

## Summary

A classic star schema for retail analytics is implemented by this model of the warehouse. It has:

- a single table of facts, `warehouse.fact_sales`
- four dimensions:
  - `warehouse.dim_customer`
  - `warehouse.dim_product`
  - `warehouse.dim_store`
  - `warehouse.dim_time`

## Grain of the fact table

The grain of `warehouse.fact_sales` is **a single row for each transaction** (`transaction_id`).

What follows from this:
- `quantity` and `revenue` are stored per transaction.
- Should a source order contain several products, the upstream ETL has to emit one row per product line at transaction
  level before this fact is loaded.

## Choices in modelling

- All dimensions use surrogate keys (`*_sk`), so joins for analytics are shielded from instability in the keys of the
  source systems.
- The fact keeps `transaction_id` as the business key that never changes, constrained to be unique so loads are
  idempotent.
- `dim_time` has a key that is deterministic, `YYYYMMDD`, which makes joins predictable and filtering by date or
  partition easy.
- Dimensions that serve (`dim_customer`, `dim_product`, `dim_store`) behave as Type 1.
- Customer history as SCD2 is available through `dim_customer_scd2`, which a dbt snapshot drives.
- Measures in `fact_sales` cannot be negative, enforced by constraints:
  - `quantity > 0`
  - `revenue >= 0`
  - `unit_price >= 0`

## Indexes, in summary

- `fact_sales(time_sk)` serves scans filtered by time.
- `fact_sales(store_sk, time_sk) INCLUDE (revenue, quantity)` serves the paths that aggregate revenue by region.
- `fact_sales(product_sk, time_sk) INCLUDE (revenue, quantity)` serves lookups of top products across recent windows.
- `fact_sales(customer_sk) INCLUDE (revenue, quantity, time_sk)` serves workloads on segmenting customers and on CLV.
- A `BRIN(ingestion_date)` index on the fact table makes range scans cheap at scale.
- Indexes for slicing support `dim_store(region, province)`, `dim_product(category, subcategory)` and
  `dim_customer(customer_segment)`.

## Upserts that are incremental and idempotent

- Records from sources arrive in `staging.*` tables.
- A gate for quality that fails fast turns away critical violations before anything is written to the warehouse.
- The source of the incremental fact is deduplicated by `transaction_id`, with the newest record taking precedence.
- Dimensions are upserted first, on natural keys (updates of Type 1).
- The upsert of the fact uses `ON CONFLICT (transaction_id) DO UPDATE`, so re-running is safe and deterministic.
- Predicates with `IS DISTINCT FROM` skip updates when values in the payload have not changed.

## What is delivered

- Schema definitions: [01_ddl_star_schema.sql](postgres/01_ddl_star_schema.sql)
- Index definitions: [02_index_strategy.sql](postgres/02_index_strategy.sql)
- SQL for incremental and idempotent loads: [03_incremental_load_upserts.sql](postgres/03_incremental_load_upserts.sql)
- Queries for analysis, as examples: [04_analytical_queries.sql](postgres/04_analytical_queries.sql)

## Order of deployment

1. Run the DDL file.
2. Run the file for the index strategy.
3. Load data into the `staging.*` tables.
4. Run the SQL for incremental upserts.
5. Run the analytical queries to validate and to report.
