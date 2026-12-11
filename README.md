# OmniStream — Enterprise-Grade End-to-End Data Engineering Platform

OmniStream is a multi-source batch and real-time Lakehouse platform built with Python, Apache Kafka, Apache Spark, Databricks, Delta Lake, dbt, and Apache Airflow following the Medallion Architecture (`bronze` → `silver` → `gold`).

> **Status:** Repository scaffold & architecture plan initialized. See `docs/architecture.md` for the system design.

## Repository Structure

```text
OmniStream/
├── ingestion/          # Python API, PostgreSQL JDBC/CDC, and Kafka producers/consumers
├── spark/              # Spark Structured Streaming & batch processing jobs
├── databricks/         # Databricks notebooks, Unity Catalog DDL, and Asset Bundles
├── dbt_project/        # Staging, intermediate, and mart SQL models + tests & snapshots
├── airflow/dags/       # Batch orchestration & streaming health/monitor DAGs
├── quality/            # Reusable data quality validation & quarantine framework
├── monitoring/         # Prometheus metrics & Grafana dashboard definitions
├── dashboards/         # Power BI / Databricks SQL analytical definitions
├── config/             # Environment-specific (dev/staging/prod) YAML configurations
├── docker/             # Local Airflow / Prometheus / Grafana support services
├── tests/              # Unit, integration, idempotency, and recovery test suites
└── docs/               # Architecture diagrams, governance, and benchmark reports
```

## Quick Setup

1. Copy `.env.example` to `.env` and populate your Databricks, Kafka, Schema Registry, and source credentials.
2. Review `config/platform.example.yaml` and create environment configs (`dev`, `staging`, `prod`).
3. Follow the approved implementation plan to build and verify each stage incrementally.
