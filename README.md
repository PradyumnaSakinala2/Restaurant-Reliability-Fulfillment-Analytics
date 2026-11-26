# Food Delivery Analytics — Advanced SQL on a Zomato-style Dataset

An end-to-end PostgreSQL analytics project on a food-delivery marketplace: 10,000
orders across 71 restaurants, 33 customers and 34 riders. I designed the relational
schema, loaded and cleaned the data, and answered 20 advanced business questions
using window functions, CTEs, correlated subqueries and conditional aggregation.

Every query in this repository has been executed against the schema and data
committed here — the full script runs top to bottom with **zero errors** and returns
27 result sets.

---

## Dataset

| Table | Rows | Description |
|---|---|---|
| `orders` | 10,000 | One row per order: item, date, time, status, amount |
| `deliveries` | 9,750 | Delivery status, delivery time, assigned rider |
| `restaurants` | 71 | Name, city, opening hours |
| `riders` | 34 | Name, sign-up date |
| `customers` | 33 | Name, registration date |

Coverage: **2023-01-01 → 2024-01-25**. Order outcomes split 9,750 completed /
250 not fulfilled — a 2.5% non-fulfilment rate, which drives several of the
questions below.

![ERD](assets/erd.png)

---

## What the analysis covers

**Customer behaviour**
- Top 5 most-ordered dishes for a named customer over a rolling 12 months
- Average order value for customers above a 750-order threshold
- High-value customers (>100K lifetime spend) and full customer lifetime value
- Churn: customers active in 2023 but absent in 2024
- Gold/Silver segmentation against the dataset-wide average order value

**Restaurant and marketplace performance**
- Revenue ranking within each city (`RANK() OVER (PARTITION BY city …)`)
- Most popular dish per city
- Month-over-month growth ratio per restaurant using `LAG()`
- Cancellation-rate comparison year over year, built from stacked CTEs
- Orders placed but never delivered, by restaurant and city
- City revenue ranking and monthly sales trend vs. previous month

**Rider operations**
- Average delivery time per rider, handling deliveries that cross midnight
- Rider efficiency outliers (fastest and slowest average times)
- Monthly rider earnings at an 8% commission on order value
- Star ratings derived from delivery duration (<15 min = 5★, 15–20 = 4★, >20 = 3★)

**Demand patterns**
- Peak ordering windows in 2-hour buckets, solved two ways — an explicit `CASE`
  ladder and an arithmetic `FLOOR(hour/2)*2` approach
- Order frequency by day of week, with the peak day per restaurant
- Seasonal demand spikes by item

---

## Sample verified output

City revenue ranking, straight from `sql/03_solutions.sql`:

| City | Revenue | Rank |
|---|---|---|
| Mumbai | 1,522,121 | 1 |
| Bengaluru | 719,642 | 2 |
| Delhi | 395,417 | 3 |
| Hyderabad | 306,639 | 4 |
| Chennai | 284,397 | 5 |

Mumbai alone accounts for more revenue than the next two cities combined.

Top items by order count: Chicken Biryani (754), Paneer Butter Masala (751),
Pasta Alfredo (729), Masala Dosa (728), Mutton Rogan Josh (718) — a notably flat
distribution, meaning no single dish carries demand.

---

## Techniques used

| Technique | Where |
|---|---|
| `RANK()` / `DENSE_RANK()` with `PARTITION BY` | per-city revenue, popular dish, top dishes |
| `LAG()` | month-over-month restaurant growth, sales trend |
| Multiple chained CTEs | year-over-year cancellation rates |
| Correlated / `NOT IN` subqueries | customer churn |
| Conditional aggregation (`COUNT(CASE WHEN …)`) | non-delivery counts, star ratings |
| `EXTRACT` / `TO_CHAR` / `INTERVAL` arithmetic | time slots, midnight-crossing delivery times |
| `LEFT JOIN` null-detection | orders placed but not delivered |

---

## Running it

Requires PostgreSQL 12+.

```bash
createdb zomato_db

# 1. create the tables
psql -d zomato_db -f sql/01_schema.sql

# 2. load the data
psql -d zomato_db -c "\copy customers   FROM 'data/customers.csv'   WITH (FORMAT csv, HEADER true, NULL '')"
psql -d zomato_db -c "\copy restaurants FROM 'data/restaurants.csv' WITH (FORMAT csv, HEADER true, NULL '')"
psql -d zomato_db -c "\copy riders      FROM 'data/riders.csv'      WITH (FORMAT csv, HEADER true, NULL '')"
psql -d zomato_db -c "\copy orders      FROM 'data/orders.csv'      WITH (FORMAT csv, HEADER true, NULL '')"
psql -d zomato_db -c "\copy deliveries  FROM 'data/deliveries.csv'  WITH (FORMAT csv, HEADER true, NULL '')"

# 3. run the analysis
psql -d zomato_db -f sql/03_solutions.sql
```

Load order matters — `orders` and `deliveries` carry foreign keys into the other
three tables.

```
.
├── sql/
│   ├── 01_schema.sql              table definitions and constraints
│   ├── 02_business_problems.sql   the 20 questions
│   └── 03_solutions.sql           the queries
├── data/                          5 CSVs, ~20k rows total
└── assets/erd.png                 entity-relationship diagram
```

---

## Notes

- `order_date` and `total_amount` are declared `NOT NULL`, so the null-handling
  section inspects and removes incomplete rows rather than inserting placeholder
  ones.
- Delivery-time arithmetic adds a one-day `INTERVAL` where `delivery_time` is
  earlier than `order_time`, so orders delivered after midnight don't produce
  negative durations.
- Question 2 is answered twice on purpose — the `CASE` ladder is readable, the
  `FLOOR(hour/2)*2` version is the one that scales to arbitrary bucket widths.

## Possible extensions

- A composite restaurant reliability score combining non-fulfilment rate, average
  delivery time and rating mix into a single ranked metric
- Materialised views for the monthly aggregates that several queries recompute
- A BI dashboard layer over the aggregate queries
- Indexes on `orders(order_date)` and `orders(restaurant_id)` to measure plan
  improvements with `EXPLAIN ANALYZE`

## License

MIT — see [LICENSE](LICENSE).
