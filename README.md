# Customer Data Cleaning and ETL Testing

## Project Overview

This project focuses on cleaning and validating synthetic customer data
using Python, pandas, and SQL.

The goal is to gain practical experience in data cleaning, ETL
(Extract, Transform, Load) testing, and data quality assurance by
simulating a real-world customer data processing workflow.

## Business Problem

Organizations collect customer information from multiple sources.
This data may contain duplicate records, missing values, invalid
entries, and inconsistent formatting.

Poor data quality can lead to inaccurate reports, incorrect business
decisions, and unreliable customer analytics.

This project aims to identify, resolve, and validate these data
quality issues before the data is used for analysis.

## Project Objectives

- Identify data quality issues in the raw customer dataset.
- Preserve the original raw data for comparison.
- Detect and resolve duplicate customer IDs.
- Handle missing and invalid values.
- Standardize inconsistent text formatting.
- Perform SQL-based data quality checks.
- Validate data accuracy after transformation.
- Compare source and target datasets.
- Generate a cleaned customer CSV file.
- Document test cases and validation results.

## Technologies Planned

| Technology | Purpose |
|------------|---------|
| Python | Data processing and automation |
| pandas | Data cleaning and transformation |
| SQL | Data validation and ETL testing |
| SQLite | Database storage and querying |
| Google Colab | Interactive Python development |
| Git | Version control |
| GitHub | Project management and documentation |

## Data Quality Issues Identified

Initial inspection of the sample customer dataset revealed
the following issues.

| Issue | Potential Impact |
|-------|------------------|
| Duplicate customer IDs | Incorrect customer counts |
| Missing age values | Incomplete demographic analysis |
| Negative age values | Inaccurate statistical results |
| Inconsistent city capitalization | Incorrect grouping and reporting |

## Data Cleaning Rules

### Rule 1: Exact Duplicate Customer Records

- Observation: Customer ID 101 appears twice, with identical name, age, and city values.
- Cleaning rule: Keep one occurrence of an exact duplicate record and remove the repeated copy from the cleaned output.
- Expected result: Customer ID 101 should occur exactly once in the cleaned dataset.
- Preserve the original file at `data/raw/customers.csv` without modification.
- Status: Rule defined; implementation and validation are pending.

## Planned ETL Testing Workflow

1. Extract raw customer data from a CSV file.
2. Inspect and profile the dataset.
3. Define data quality rules and test cases.
4. Transform and clean the customer data.
5. Load the cleaned data into a database.
6. Execute SQL validation checks.
7. Compare source and target data.
8. Document test results and findings.

## Project Status

🚧 In Progress — Project setup, initial data exploration, and duplicate-record cleaning rule defined.

## Data Privacy

This project uses synthetic customer data for educational
and portfolio purposes. No real customer information is used.
