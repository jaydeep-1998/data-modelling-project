# Data Modelling Project — Catalog Documentation

## Overview

This catalog (`data_modelling_project`) is a hands-on, end-to-end data modelling project built in Databricks. It takes raw, e-commerce-style source data and models it through a classic medallion architecture (source → silver), demonstrates **SCD Type 1** and **SCD Type 2** handling for customers, and builds the same star-schema and snowflake-schema warehouses in two gold schemas for direct comparison.

All work lives in **7 versioned notebooks** in `/Workspace/Users/jaydeepbhalala.ca@gmail.com/data-modelling-project` (a Git folder synced to GitHub).

## Architecture / Data Flow

1. **Source layer (`source` schema)** — landing zone for raw files; no tables are currently materialized here.
2. **Bronze (raw ingestion, everything as strings)** — notebooks `01_SCD1_source_to_bronze` and `03_SCD2_source_to_bronze` land raw customer data with `_rescued_data` + `insert_timestamp` audit columns.
3. **Silver (standardized + SCD)** — notebooks `02` and `04` standardize types, run data-quality checks, and merge SCD Type 1 (`silver.scd1`) and SCD Type 2 (`silver.scd2`). Notebook `05_Create_silver_Tables` builds the normalized business entities: customers, orders, order_items, products, subcategories, categories, brands, payments, cities, states, countries.
4. **Gold (dimensional models)** — notebook `06_Gold_snowflake` builds the snowflake schema; notebook `07_Gold_star` builds the star schema.

## Schema: `bronze` (raw)

| Table | Description |
| --- | --- |
| `bronze.scd` | Raw landing for the SCD Type 1 pipeline (legacy). |
| `bronze.scd2` | Raw landing for the SCD Type 2 pipeline. |

**`bronze.scd2` columns:** `customer_id`, `first_name`, `email`, `city`, `registration_date`, `last_updated_ts` (all STRING, as landed), plus `_rescued_data` (STRING) and `insert_timestamp` (TIMESTAMP).

## Schema: `silver` (standardized + SCD)

### SCD tables

| Table | Description |
| --- | --- |
| `silver.scd1` | SCD Type 1 customer history (legacy, in-place updates). |
| `silver.scd2` | SCD Type 2 customer history (see design below). |

**`silver.scd2` columns:** `customer_id`, `first_name`, `email`, `city` (STRING), `registration_date`, `last_updated_ts`, `insert_timestamp`, `start_ts`, `end_ts` (TIMESTAMP), `is_current` (BOOLEAN).

**SCD2 design:**

* A new version row is inserted when `first_name`, `email`, `city`, or `registration_date` changes **and** the source `last_updated_ts` is newer than the current `start_ts`.
* The merge closes the old row (`end_ts` set, `is_current = false`) and inserts the new one (`end_ts = '9999-12-31'`-style open, `is_current = true`).
* Each run dedupes to the latest row per customer.

### Normalized business entities (created by notebook 05)

| Table | Columns |
| --- | --- |
| `silver.customers` | `customer_id`, `customer_name`, `email`, `phone`, `city_id`, `registration_date` — joins to cities/countries. |
| `silver.orders` | `order_id`, `customer_id`, `order_date`, `order_status`, `payment_id`, `order_total` — joins to order_items and payments. |
| `silver.order_items` | `order_item_id`, `order_id`, `product_id`, `quantity`, `unit_price`, `discount_amount`, `line_total`. |
| `silver.products` | `product_id`, `product_name`, `subcategory_id`, `brand_id`, `unit_price`, `is_active` — joins to subcategories/categories. |

**Reference/dimension entities:** `silver.subcategories`, `silver.categories`, `silver.brands`, `silver.payments`, `silver.cities`, `silver.states`, `silver.countries`.

## Schema: `gold_star` (star schema, notebook 07)

| Table | Type | Description |
| --- | --- | --- |
| `gold_star.fact_sales` | — | Order-line-level fact joining orders + order_items. Columns: `order_id`, `customer_id`, `order_date`, `order_status`, `payment_id`, `order_total`, `order_item_id`, `product_id`, `quantity`, `unit_price`, `discount_amount`, `line_total`. |
| `gold_star.dim_customer` | MANAGED | Denormalized customer dimension: `customer_id`, `customer_name`, `email`, `phone`, `city_name`, `state_name`, `country_name` (city/state/country names flattened in — characteristic of a star schema). |
| `gold_star.dim_date` | — | Date dimension. |
| `gold_star.dim_product` | MANAGED | Product dimension. |
| `gold_star.dim_payments` | VIEW | Payment dimension. |

## Schema: `gold_snowflake` (snowflake schema, notebook 06)

| Table | Type | Description |
| --- | --- | --- |
| `gold_snowflake.fact_sales` | — | Same fact grain and columns as `gold_star.fact_sales`. |
| `gold_snowflake.dim_customers` | VIEW | Normalized customer dimension (IDs, not flattened names). |
| `gold_snowflake.dim_brands` | VIEW | Brand dimension. |
| `gold_snowflake.dim_categories` | VIEW | Category dimension. |
| `gold_snowflake.dim_products` | VIEW | Product dimension. |
| `gold_snowflake.dim_subcategories` | VIEW | Subcategory dimension. |
| `gold_snowflake.dim_payments` | VIEW | Payment dimension. |
| `gold_snowflake.dim_date` | MANAGED | Date dimension. |
| `gold_snowflake.dim_geography` | MANAGED | Geography split out into its own dimension (cities/states/countries) — the hallmark difference vs. the star, where geography is embedded in `dim_customer`. |

## Star vs Snowflake — What This Project Demonstrates

| | Star (`gold_star`) | Snowflake (`gold_snowflake`) |
| --- | --- | --- |
| Dimensions | Fewer, denormalized | Normalized, separate tables |
| Geography | City/state/country names live directly in `dim_customer` | Split out into `dim_geography` (plus categories, subcategories, brands — several as views over silver) |
| Trade-off | Faster, simpler joins for analytics | Less redundancy, more joins |

## Notebooks (versioned in the Git folder)

| # | Notebook | Output |
| --- | --- | --- |
| 1 | `01_SCD1_source_to_bronze` | Raw customer data → `bronze.scd` |
| 2 | `02_SCD1_bronze_to_silver` | Standardize + SCD1 merge → `silver.scd1` |
| 3 | `03_SCD2_source_to_bronze` | Raw customer data → `bronze.scd2` |
| 4 | `04_SCD2_bronze_to_silver` | Standardize, DQ checks, SCD2 merge → `silver.scd2` |
| 5 | `05_Create_silver_Tables` | Normalized silver business entities |
| 6 | `06_Gold_snowflake` | `gold_snowflake` warehouse |
| 7 | `07_Gold_star` | `gold_star` warehouse |

## Data Date Ranges

* Customer registrations: **2024-01-10 to 2024-03-15**
* Orders: **2024-04-01 to 2024-04-03**
