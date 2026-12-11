# OmniStream Architecture Overview

## 1. End-to-End Data Flow

```text
[Shopify / Stripe / CRM REST APIs] ──┐
[PostgreSQL (JDBC / CDC)]            ├──> [Python Extraction + Watermarks] ──> [Bronze Delta]
[CSV / Excel Product Catalog]        ┘                                               │
                                                                                     ▼
[Website Clickstream / Order Events] ──> [Kafka + Schema Registry] ──> [Spark Streaming] ──> [Bronze Delta]
                                                │                                            │
                                                └──> [orders_dlq]                            ▼
                                                                                      [Silver Delta]
                                                                                     (Dedupe + Quarantine)
                                                                                             │
                                                                                             ▼
                                                                                      [Gold Star Schema]
                                                                                     (dbt + SCD Type 2)
                                                                                             │
                                                                                             ▼
                                                                              [Databricks SQL / Power BI]
```

## 2. Medallion Layers (`ecommerce_catalog`)

- **Bronze (`ecommerce_catalog.bronze`)**: Append-only raw records with ingestion timestamps, source metadata, schema version, and Kafka offsets/partitions.
- **Silver (`ecommerce_catalog.silver`)**: Deduplicated, schema-validated, type-cast entities (`customers`, `orders`, `payments`, `products`, `website_events`) merged via Delta `MERGE`; invalid rows routed to `ecommerce_catalog.quarantine`.
- **Gold (`ecommerce_catalog.gold`)**: Dimensional star schema (`fact_orders`, `fact_payments`, `fact_sales`, `dim_customer` SCD2, `dim_product`, `dim_date`, `dim_payment`) and business marts (`daily_sales`, `monthly_revenue`, `customer_metrics`, `product_performance`, `payment_analytics`, `customer_lifetime_value`) built via dbt.
