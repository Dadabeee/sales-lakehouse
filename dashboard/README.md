# Dashboard for executives

Set `DASHBOARD_CURRENCY=CAD|USD|GBP`, where CAD is the default. Monetary queries against the warehouse and against Gold
both filter on that currency, and no FX conversion is done. The page names the currency that is selected, and amounts
carry no dollar prefix that could be read ambiguously. To get the new currency column, rebuild Gold files that predate
it. In Gold, top products for a period are summed from the top-10 rows of each day, and they are labelled as truncated
candidates. Choosing stores turns off the Gold product query, the ranking and the export, because those aggregates have
no attribution to a store, and the page explains this limit. Highlights of product share from Gold are left out. For a
complete ranking by period and store, use warehouse facts. Shares of revenue in tables describe only the rows displayed.
The present evidence of Spark correctness does not establish how pages render in a browser, nor a warehouse that is
deployed.

A Streamlit dashboard aimed at executive stakeholders, showing:

- Total revenue
- Average value of an order
- Total number of orders
- The top 5 stores
- The top 5 products
- How revenue trends over time

It also provides:
- A form for filters that applies in batches (apply and reset)
- Presets for date ranges (7, 30 or 90 days, quarter to date, or custom)
- Changes in KPIs against the previous period, when there is enough history
- A panel of operational highlights, with top contributors and callouts for peak days
- A revenue trend drawn as a daily line plus a 7-day smoothing
- An overview that leads with charts, with detailed tables that can be exported to CSV
- Filters on date range and on stores
- Focus states for the keyboard that are visible on interactive controls
- Support for reduced motion through `prefers-reduced-motion`
- An abstraction over data access, covering the warehouse and Gold backends

## Where data comes from

There are two modes at runtime:

1. `warehouse`, the default, queries the star schema of the Postgres warehouse.
2. `gold` queries the Gold datasets in Parquet.

An environment variable selects the source:

```bash
export DASHBOARD_DATA_SOURCE=warehouse
```

## Running it locally

### 1. Install the dependencies

```bash
pip install -r dashboard/requirements.txt
```

### 2. Set up the environment

An example for warehouse mode:

```bash
export DASHBOARD_DATA_SOURCE=warehouse
export WAREHOUSE_DSN=postgresql+psycopg://postgres:postgres@localhost:5432/sales_analytics
export WAREHOUSE_SCHEMA=warehouse
```

An example for Gold mode:

```bash
export DASHBOARD_DATA_SOURCE=gold
export GOLD_BASE_PATH=data/lakehouse/gold
```

### 3. Start the dashboard

```bash
streamlit run dashboard/app.py
```

## What the KPIs mean

The definitions of KPIs are in [dashboard/docs/kpi-definitions.md](docs/kpi-definitions.md).
