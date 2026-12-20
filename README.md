# Data Engineering Portfolio

A collection of hands-on data engineering projects exploring cloud ETL, distributed processing, data warehousing, streaming architectures, and analytical data models.

These projects include individual technical implementations and collaborative work completed during data engineering training. Original collaborators and project affiliations are acknowledged below.

## 1. Healthcare Insurance Data Pipeline

**Context:** Takeo Data Engineering Bootcamp - Capstone Project

An end-to-end analytics pipeline designed to integrate healthcare insurance datasets and answer 13 business questions involving claims, subscribers, hospitals, and insurance policy groups.

### Architecture

Raw CSV files in S3 -> Databricks / PySpark -> Amazon Redshift -> SQL Analytics

### Implementation

- Cleaned and standardized patient, subscriber, claims, and insurance group datasets.
- Developed reusable configuration and Spark session modules.
- Organized analytical processing into 13 individual business use cases.
- Designed a warehouse-based approach for analyzing insurance and healthcare data.
- Documented requirements and solution architecture.

### My Contribution

Implemented the data cleaning scripts, analytical use cases, and project documentation as part of my capstone.

**Technologies:** Python, PySpark, Databricks, Amazon S3, Redshift Serverless, SQL, Jira

AWS EMR Studio was identified as a deployment target.

---

## 2. COVID-19 Analytics Pipeline

**Context:** Takeo Data Engineering Bootcamp

An AWS data pipeline that integrates state-level COVID-19 case, mortality, and testing datasets into an analytics-ready warehouse.

### Architecture

S3 Bronze -> AWS Glue Silver -> AWS Glue Gold -> Amazon Redshift

### Implementation

- Standardized raw CSV datasets into partitioned Parquet files.
- Applied a Bronze, Silver, and Gold medallion architecture.
- Developed date and state dimension tables.
- Built fact tables for daily cases and testing metrics.
- Prepared Redshift table definitions and analytical SQL queries.

### My Contribution

Developed the PySpark transformation jobs, dimensional data model, Redshift SQL scripts, and project documentation.

**Technologies:** AWS S3, AWS Glue, PySpark, Amazon Redshift, Athena, SQL

**Data sources:** The New York Times and COVID Tracking Project.

---

## 3. Automated AWS ETL Pipeline

**Context:** Takeo Data Engineering Bootcamp

An event-driven pipeline that automatically processes CSV files uploaded to Amazon S3 and converts them into compressed Parquet datasets.

### Architecture

S3 Event Notification -> SQS -> Lambda -> AWS Glue -> S3 Parquet Output

### Implementation

- Configured S3 event notifications and SQS message handling.
- Developed a Lambda function to trigger Glue ETL jobs.
- Implemented CSV-to-Parquet conversion using PySpark.
- Handled URL-encoded filenames and S3 notification test events.
- Used CloudWatch logs to validate execution and troubleshoot issues.

### Validation

The documented test Glue job completed in 71 seconds and produced Snappy-compressed Parquet output.

**Technologies:** AWS S3, SQS, Lambda, Glue, CloudWatch, Python, PySpark

---

## 4. Stock Market Streaming Data Pipeline

**Context:** Collaborative Data Warehousing Project

**Collaborators:** [invictusaman](https://github.com/invictusaman) and [SajalCodeHub](https://github.com/SajalCodeHub)

**Status:** In development

A collaborative streaming project designed to ingest live stock market trade events and transform them into analytical datasets.

### Architecture

Alpaca WebSocket -> Kafka -> MinIO -> dbt Bronze/Silver/Gold

Apache Airflow supports workflow orchestration.

### Project Design

- Streaming ingestion through a Kafka event broker.
- Raw trade event storage in S3-compatible MinIO.
- Dead-letter queue for event handling.
- Medallion transformations using dbt.
- Docker-based local development environment.

### My Verified Contributions

- Project initialization and configuration.
- Environment configuration and Kafka setup documentation.
- Technical README development.
- Pull request workflow and project structure.

**Technologies:** Python, Apache Kafka, MinIO, dbt, Apache Airflow, Docker

---

## Additional Projects

- [Fintech Transaction Pipeline](https://github.com/SajalCodeHub/Fintech-pipeline)
- [AWS Event-Driven Pipeline](https://github.com/SajalCodeHub/Aws-event-driven-pipeline)
- [SentinelOps](https://github.com/SajalCodeHub/SentinelOps)

## About This Portfolio

This repository contains project case studies rather than mirrors of private source repositories. No confidential datasets, credentials, or restricted source code are included.

Training projects were completed through Takeo Data Engineering Bootcamp. Collaborative work is credited to the original contributors.

[GitHub Profile](https://github.com/SajalCodeHub) | [LinkedIn](https://www.linkedin.com/in/sajal-bhattarai-912347216)