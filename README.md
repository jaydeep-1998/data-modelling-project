# Data-modelling-project

# Data Modelling Project: SCD Types + Star vs Snowflake on Databricks

A hands-on, end-to-end data modelling project built on **Databricks (Unity Catalog, Delta Lake, PySpark, SQL)**. It takes raw e-commerce style data through a **medallion architecture** (Source → Bronze → Silver → Gold), shows how **Slowly Changing Dimensions (SCD Type 1 and Type 2)** are handled for customers, and builds the **same sales warehouse twice**, once as a **star schema** and once as a **snowflake schema**, so the two designs can be compared directly.

---

## What This Project Demonstrates

- Incremental file ingestion with **Auto Loader** into a Bronze layer
- Standardization and **data quality checks** (with quarantining of bad rows) in Silver
- **SCD Type 1** (overwrite, no history) vs **SCD Type 2** (full history) using Delta `MERGE`
- Building **normalized business entities** in Silver
- Designing **Gold dimensional models**: star schema vs snowflake schema
- Analytical SQL queries on top of both models

---

## Architecture

```
 CSV files (Unity Catalog Volume)
        │
        ▼
 ┌──────────────┐    Auto Loader (AvailableNow)
 │   BRONZE     │    raw, all columns as STRING
 │ bronze.scd   │    + _rescued_data + insert_timestamp
 │ bronze.scd2  │
 └──────┬───────┘
        │  standardize → DQ checks → MERGE
        ▼
 ┌──────────────┐
 │   SILVER     │    silver.scd1  (SCD Type 1)
 │              │    silver.scd2  (SCD Type 2)
 │              │    customers, orders, order_items, products,
 │              │    subcategories, categories, brands, payments,
 │              │    cities, states, countries
 └──────┬───────┘
        │
        ├──────────────► gold_star       (denormalized star schema)
        └──────────────► gold_snowflake  (normalized snowflake schema)
```

---

## Repository Structure

| # | Notebook | Purpose | Output |
|---|----------|---------|--------|
| 1 | `01_SCD1_source_to_bronze.ipynb` | Ingest raw customer CSVs with Auto Loader | `bronze.scd` |
| 2 | `02_SCD1_bronze_to_silver.ipynb` | Standardize, run DQ checks, SCD1 upsert | `silver.scd1` |
| 3 | `03_SCD2_source_to_bronze.ipynb` | Ingest raw customer CSVs for the SCD2 flow | `bronze.scd2` |
| 4 | `04_SCD2_bronze_to_silver.ipynb` | Standardize, DQ checks, SCD2 merge with history | `silver.scd2` |
| 5 | `05_Create_silver_Tables.ipynb` | Load CSVs from a volume into normalized Silver Delta tables | `silver.*` business entities |
| 6 | `06_Gold_snowflake.ipynb` | Build the snowflake-schema warehouse | `gold_snowflake.*` |
| 7 | `07_Gold_star.ipynb` | Build the star-schema warehouse | `gold_star.*` |

`catalog_documentation.md` holds the full catalog reference (schemas, tables, and columns).

---

## Layer Details

### Bronze: raw ingestion

- Notebooks `01` and `03` use **Auto Loader** (`cloudFiles`, CSV) with a `Trigger.AvailableNow` batch run, so each execution picks up only **new files** and appends them.
- All source columns land as `STRING`, with two audit columns: `_rescued_data` and `insert_timestamp`.

### Silver: standardized + SCD

Notebooks `02` and `04` share the same preparation steps:

1. **Full or incremental load**: a notebook widget `insert_timestamp` controls this. Leave it empty for a full load, or provide a timestamp to process only newer Bronze rows.
2. **Standardization**: `first_name` is trimmed and title-cased, `email` is trimmed and lower-cased, and `registration_date` and `last_updated_ts` are cast to timestamps.
3. **Data quality checks**: each row is flagged with the checks it fails (null or empty `customer_id` or `first_name`, invalid email format, and so on). Valid rows continue to Silver and failing rows are quarantined.

**SCD Type 1 (`silver.scd1`)**: a `MERGE` on `customer_id`. Matching rows are updated in place (no history is kept), new rows are inserted, and an older source row never overwrites a newer one.

**SCD Type 2 (`silver.scd2`)**: history is preserved with `start_ts`, `end_ts`, and `is_current`:

- A new version is inserted when `first_name`, `email`, `city`, or `registration_date` changes **and** the incoming `last_updated_ts` is newer than the current row's `start_ts`.
- The previous version is closed (`end_ts` set, `is_current = false`) and the new version becomes the current row (`is_current = true`, `end_ts` open).
- Each run dedupes to the latest record per customer before merging.

**Normalized business entities (notebook 05)**: `customers`, `orders`, `order_items`, `products`, `subcategories`, `categories`, `brands`, `payments`, `cities`, `states`, and `countries`, created from CSVs as Delta tables.

### Gold: dimensional models

Both gold schemas share the same fact table grain, **one row per order line**, built by joining `orders` and `order_items`.

#### Star schema (`gold_star`)

| Table | Description |
|-------|-------------|
| `fact_sales` | Order-line fact: order, customer, product, payment, quantity, unit price, discount, line total |
| `dim_customer` | Denormalized: city, state, and country names are flattened into the dimension |
| `dim_product` | Denormalized: brand, subcategory, and category attributes are flattened in |
| `dim_date` | Calendar dimension (2024-01-01 to 2026-12-31) with year, quarter, month, weekday, weekend flag, and fiscal year |
| `dim_payments` | Payment method, status, and date |

#### Snowflake schema (`gold_snowflake`)

| Table | Description |
|-------|-------------|
| `fact_sales` | Same grain and columns as the star fact |
| `dim_customers` | Normalized, keeps `city_id` instead of flattened names |
| `dim_geography` | Cities, states, and countries split out into their own dimension |
| `dim_products` → `dim_subcategories` → `dim_categories` | Product hierarchy kept as separate normalized tables |
| `dim_brands` | Brand dimension |
| `dim_date`, `dim_payments` | Same as the star schema |

---

## Star vs Snowflake: Side by Side

| | Star (`gold_star`) | Snowflake (`gold_snowflake`) |
|---|---|---|
| Dimension design | Fewer, denormalized | Normalized, split into sub-dimensions |
| Geography | City, state, and country live inside `dim_customer` | Separate `dim_geography` |
| Product hierarchy | Flattened into `dim_product` | `dim_products` → `dim_subcategories` → `dim_categories` |
| Query complexity | Fewer joins, simpler | More joins |
| Redundancy | More repeated values | Less redundancy |
| Best for | Fast, simple analytics and BI | Storage efficiency and consistent hierarchies |

### Example analytical queries

- **Snowflake**: sales amount, order count, and item count by **category and fiscal year**. This requires joining the fact table through products → subcategories → categories → date.
- **Star**: orders, items sold, quantity, revenue, discounts, average line total, and **average revenue per order** by **year and category**, with just two dimension joins.

---

## Tech Stack

- **Databricks** with Unity Catalog (catalog `data_modelling_project`, schemas `source`, `bronze`, `silver`, `gold_star`, `gold_snowflake`)
- **Delta Lake** (`MERGE`, managed tables, views)
- **PySpark** and **Spark SQL**
- **Auto Loader** (`cloudFiles`) for incremental ingestion
- **Unity Catalog Volumes** for landing raw files
- **Git folder** integration with GitHub

---

## Data Date Ranges

- Customer registrations: 2024-01-10 to 2024-03-15
- Orders: 2024-04-01 to 2024-04-03

---

## How to Run

1. Create the catalog and schemas (`source`, `bronze`, `silver`, `gold_star`, `gold_snowflake`) and a volume (`source.demo_volume`) in Unity Catalog.
2. Upload the sample CSVs to the volume:
   - `scd1/input_files/` for the SCD1 customer files
   - `scd2/input_files/` for the SCD2 customer files
   - `silver_data/` for the business-entity CSVs
3. Run the notebooks in order, **01 → 07**. Run `02` and `04` with an empty `insert_timestamp` widget for a full load.
4. To test SCD behaviour, drop a new customer file with changed values into the input folder, re-run `01` (or `03`) to ingest it, then re-run `02` (or `04`) with the previous run's `insert_timestamp` as an incremental load. Compare `silver.scd1` (overwritten) with `silver.scd2` (history preserved).
5. Run the sample queries in `06` and `07` to compare the two Gold models.

---

## Key Learnings

- When to choose **SCD1 vs SCD2**: overwrite when history doesn't matter, version rows when it does.
- Why **Bronze stays raw** (all strings plus audit columns) and Silver is where types, cleaning, and quality rules are applied.
- The **trade-off between star and snowflake**: simpler, faster joins versus reduced redundancy and cleaner hierarchies.
- Building **idempotent, incremental pipelines** with Auto Loader checkpoints and timestamp-based loads.

---

## Author

**Jaydeep** ([@jaydeep-1998](https://github.com/jaydeep-1998))
