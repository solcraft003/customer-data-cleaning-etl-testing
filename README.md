# AI-Powered Customer Data Cleaning and ETL Testing

## Project Overview

This project focuses on building a customer data cleaning and validation pipeline using Python, pandas and SQL, with planned AI integration.

The goal is to gain practical experience in data engineering, ETL (Extract, Transform, Load) testing, data quality assurance and AI-assisted data quality workflows using synthetic customer data.

## Business Problem

Customer data collected from multiple sources may contain duplicate records, missing values, invalid entries and inconsistent formatting. Poor data quality can lead to inaccurate reports and unreliable business decisions.

This project aims to identify, clean and validate these issues before the data is used downstream.

## Project Objectives

- Identify data quality issues in the raw customer dataset.
- Preserve the original raw data for comparison.
- Detect and resolve duplicate customer IDs.
- Handle missing and invalid values.
- Standardize inconsistent text formatting.
- Generate a cleaned customer CSV file.
- Load cleaned data into a database.
- Perform SQL-based data quality checks.
- Compare source and target datasets and validate transformations.
- Document test cases and validation results.
- Automate ETL testing and introduce pipeline logging.
- Integrate AI to assist with data quality analysis and troubleshooting.

## Technologies Planned

| Technology | Purpose |
|------------|---------|
| Python | Data processing and automation |
| pandas | Data cleaning and transformation |
| SQL | Data validation and ETL testing |
| SQLite / PostgreSQL | Database storage and querying |
| Jupyter Notebook / Google Colab | Interactive Python development |
| AI / LLM tools | Data quality explanations and assistance |
| Git and GitHub | Version control and documentation |

## Data Quality Issues Identified

| Issue | Potential Impact |
|-------|------------------|
| Duplicate customer IDs | Incorrect customer counts |
| Missing age values | Incomplete demographic analysis |
| Negative age values | Inaccurate statistical results |
| Inconsistent city capitalization | Incorrect grouping and reporting |

## Data Cleaning Rules

### Rule 1: Exact Duplicate Customer Records

- Observation: Customer ID 101 appears twice, with identical name, age and city values.
- Cleaning rule: Retain one occurrence of an exact duplicate and remove the repeated copy from the cleaned output.
- Expected result: Customer ID 101 occurs exactly once in the cleaned dataset.
- Preserve the original file at `data/raw/customers.csv` without modification.
- Status: Rule defined; implementation and validation are pending.

## Planned ETL Workflow

1. Extract customer data from the raw CSV file.
2. Inspect and profile the dataset.
3. Define data quality rules and test cases.
4. Clean and transform the data using Python and pandas.
5. Save the cleaned data and load it into a database.
6. Execute SQL validation checks.
7. Compare source and target datasets.
8. Document validation results and automate testing.
9. Integrate an AI-assisted data quality layer.

## Planned AI Integration

The AI data quality assistant will be developed after the core ETL pipeline is established.

- Explain detected data quality issues.
- Suggest suitable cleaning and validation rules.
- Generate summaries of validation results.
- Assist with troubleshooting and explain pipeline failures.
- Convert natural language questions into read-only SQL queries.

AI-generated suggestions and queries will be reviewed and validated using Python and SQL. AI will not automatically modify raw data or execute unverified database changes.

## Project Progress

- [x] Repository setup
- [x] Raw synthetic customer CSV added
- [x] Initial data quality issues identified
- [x] First duplicate-record cleaning rule documented
- [x] AI-assisted learning guidelines added in AGENTS.md
- [ ] Implement data cleaning
- [ ] Generate cleaned CSV
- [ ] Load data into a database
- [ ] Implement SQL validation and ETL test cases
- [ ] Automate testing and logging
- [ ] Implement AI data quality assistant

## Project Status

🚧 In Progress

The project is being developed incrementally through hands-on learning. AI-powered project features are planned, not yet implemented.

## Data Privacy

This project uses synthetic customer data for educational and portfolio purposes. No real customer information is used. API keys and other credentials will not be committed to the repository.
