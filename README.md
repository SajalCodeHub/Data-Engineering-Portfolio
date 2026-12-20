# Data Engineering Portfolio

A collection of data engineering projects spanning batch and streaming pipelines, cloud-native ETL, dimensional modeling, and analytical data platforms.

## Healthcare Insurance Data Pipeline

Developed as a capstone project during the Takeo Data Engineering Bootcamp, this pipeline integrates healthcare insurance datasets into a centralized analytical warehouse.

### Architecture

Amazon S3 -> Databricks / PySpark -> Amazon Redshift -> Analytical Outputs

### Implementation

- Integrated datasets covering patients, claims, subscribers, hospitals, diseases, and insurance policy groups.
- Developed PySpark scripts for data cleaning, standardization, deduplication, and missing-value handling.
- Loaded processed datasets into Redshift Serverless.
- Implemented 13 analytical use cases covering insurance claims, policy profitability, hospital utilization, subscriber demographics, and premium analysis.
- Resolved Databricks Serverless storage-access limitations using Boto3-based S3 ingestion.
- Separated shared configuration, Spark initialization, transformation logic, and analytical processing into reusable Python modules.

The system design also incorporates AWS EMR Studio as a Spark execution environment.

**Technologies:** Python, PySpark, Databricks, Boto3, Amazon S3, Redshift Serverless, SQL, AWS EMR Studio

---

## COVID-19 Analytics Pipeline

An AWS data engineering project that integrates U.S. state-level COVID-19 case and testing datasets into a dimensional analytics warehouse.

Developed during the Takeo Data Engineering Bootcamp.

### Architecture

S3 Bronze -> Glue Silver -> Glue Gold -> Redshift

### Implementation

- Integrated datasets from The New York Times, the COVID Tracking Project, and state reference data.
- Standardized raw CSV files into partitioned Parquet datasets using PySpark.
- Implemented Bronze, Silver, and Gold processing layers.
- Designed a star schema with date and state dimensions and separate fact tables for cases and testing.
- Loaded analytical tables into Redshift using COPY commands.
- Developed SQL queries for state-level case trends, testing activity, and positivity-rate analysis.

**Technologies:** AWS S3, AWS Glue, PySpark, Amazon Redshift, Athena, SQL, Parquet

---

## Stock Market Streaming Pipeline

A collaborative data engineering project designed to ingest live stock market trades and transform streaming events into analytical datasets.

Developed with [invictusaman](https://github.com/invictusaman).

### Architecture

Alpaca WebSocket -> Apache Kafka -> MinIO -> dbt -> Analytical Models

### Technical Design

- Python-based ingestion of stock trade events through the Alpaca WebSocket API.
- Kafka messaging for separating event producers from downstream processing.
- Dead-letter queue design for handling failed messages.
- S3-compatible object storage using MinIO.
- Bronze, Silver, and Gold transformations for cleaning, deduplication, and OHLCV aggregation.
- Apache Airflow for workflow orchestration.
- Containerized development infrastructure using Docker Compose.

I contributed to the project structure, environment configuration, Kafka setup documentation, and collaborative development workflow.

**Technologies:** Python, Apache Kafka, MinIO, dbt, Apache Airflow, Docker, Alpaca Markets API

---

## Automated AWS ETL Pipeline

An event-driven data processing pipeline that automatically converts incoming CSV files into compressed Parquet datasets.

Developed during the Takeo Data Engineering Bootcamp.

### Architecture

S3 Event Notification -> Amazon SQS -> AWS Lambda -> AWS Glue -> Amazon S3

### Implementation

- Configured S3 event notifications to initiate processing when new files arrive.
- Used SQS to decouple file ingestion from downstream processing.
- Implemented Lambda functions to extract event metadata and trigger Glue jobs.
- Developed PySpark transformations for CSV-to-Parquet conversion.
- Handled URL-encoded filenames and S3 notification test events.
- Used CloudWatch logs to troubleshoot and validate execution.

A documented test run completed the Glue processing job in 71 seconds and produced Snappy-compressed Parquet output.

**Technologies:** Amazon S3, Amazon SQS, AWS Lambda, AWS Glue, CloudWatch, PySpark, Python

---

## Additional Engineering Projects

| Project | Focus |
|---|---|
| [Ecom Data Platform](https://github.com/SajalCodeHub/Ecom-data-platform) | Kafka, Snowflake, dbt, Airflow, Terraform, data quality |
| [Fintech Transaction Pipeline](https://github.com/SajalCodeHub/Fintech-pipeline) | Batch processing, medallion architecture, financial analytics |
| [AWS Event-Driven Pipeline](https://github.com/SajalCodeHub/Aws-event-driven-pipeline) | Queue-driven cloud ETL |
| [ANCHOR](https://github.com/SajalCodeHub/Anchor-recovery-app) | PostgreSQL, time-series analytics, database security |
| [SentinelOps](https://github.com/SajalCodeHub/SentinelOps) | Security event analytics, detection engineering, incident correlation |

## Author

Sajal Bhattarai

[GitHub](https://github.com/SajalCodeHub) |
[LinkedIn](https://www.linkedin.com/in/sajal-bhattarai-912347216)