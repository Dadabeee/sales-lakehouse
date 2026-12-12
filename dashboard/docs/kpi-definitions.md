# How the KPIs are defined

## What this covers

The executive dashboard in [`app.py`](C:/Users/USER/sales-lakehouse/dashboard/app.py) uses the KPI definitions below.

Filters in effect:
- A range of dates (`start_date` through `end_date`)
- A store filter, optional (a list of `store_id`)

## Total revenue

Meaning:
- `revenue` summed over every transaction that passes the filters.

Calculation:
- `Total Revenue = SUM(revenue)`

Remarks:
- Revenue is taken to be the net revenue of a transaction at the grain of the fact table.
- Currencies have to be normalised upstream, before loading into the warehouse or Gold.

## Average order value (AOV)

Meaning:
- Revenue per transaction, averaged across the filtered scope.

Calculation:
- `AOV = SUM(revenue) / COUNT(transactions)`

Remarks:
- Each row of the fact table is one transaction, so `COUNT(*)` gives the count of orders.
- It measures the value of an average transaction, not the price of an average item.

## The 5 top stores

Meaning:
- Stores ordered by their total revenue inside the filtered scope.

How they are ranked:
1. Total revenue, highest first
2. Ties resolved by whatever deterministic ordering the backend query engine applies

Fields returned:
- `store_id`
- `store_name` (in warehouse mode; in Gold mode `store_id` stands in for it)
- `revenue`
- `orders`

## The 5 top products

Meaning:
- Products ordered by their total revenue inside the filtered scope.

Fields returned:
- `product_id`
- `product_name` (in warehouse mode; in Gold mode `product_id` stands in for it)
- `revenue`
- `orders`

In Gold mode:
- The ranking of products comes from the aggregate datasets in Gold.

## Revenue over time

Meaning:
- A series of revenue per day across the chosen range of dates.

Calculation for each day:
- `Daily Revenue = SUM(revenue) GROUP BY report_date`

Chart:
- A line chart whose daily points are sorted by date.
