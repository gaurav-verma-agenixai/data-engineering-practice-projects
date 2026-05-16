# data-engineering-practice-projects

A curated collection of **project problem statements** to practice data engineering and AWS cloud skills.

## Important
- This repository contains **problem statements only**.
- **No solutions are included**.

## Curation model
Projects are organized by role level and expected complexity:

| Role level | Complexity | Focus |
| --- | --- | --- |
| Entry level | Beginner to Intermediate | Core ingestion, transformation, and cloud fundamentals |
| Mid-Senior | Intermediate to Advanced | Scalable pipelines, orchestration, and data quality |
| Senior | Advanced to Expert | Platform design, governance, reliability, and optimization |

## Problem statement collection

### Entry level
1. Build an AWS S3 to Redshift pipeline for daily CSV sales ingestion with basic validation and load reporting.
2. Create a PySpark job on AWS Glue to clean and standardize customer profile records from multiple sources.
3. Design a lightweight batch workflow with AWS Lambda and EventBridge to aggregate daily application logs.

### Mid-Senior
1. Design and implement an incremental ELT framework using Airflow and dbt for multi-domain analytics marts.
2. Build a streaming pipeline using Kinesis, Lambda, and S3 to process clickstream events with late-arrival handling.
3. Create a robust data quality layer with automated checks, alerting, and SLA tracking across critical datasets.

### Senior
1. Architect a multi-account AWS data platform with centralized governance, fine-grained access control, and cost controls.
2. Define a migration strategy from on-prem ETL to cloud-native lakehouse architecture with zero-downtime cutover.
3. Design reliability standards for mission-critical pipelines, including SLOs, runbooks, incident response, and observability.
