Overview
========
A data engineering project for collecting, processing, and analysing urban service-request data. The pipeline uses NYC-style civic complaint records and stores the processed results in PostgreSQL for reporting and analytics.

Architecture
================

The pipeline is:

Urban service-request API → Azure Storage → Azure Data Factory → PostgreSQL → Power BI

Apache Airflow orchestrates the workflow,

Technology Stack
===========================
- Apache Airflow/Astro
- PostgreSQL 18
- pgAdmin
- Docker Compose
- Azure Data Factory
- Azure Blob Storage
- Polars
- Power BI
- Python
