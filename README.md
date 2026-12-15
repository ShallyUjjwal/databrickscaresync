# CareSync – Healthcare Data Engineering Project

CareSync is a healthcare data engineering project developed while following a hands-on Azure Data Engineering tutorial.

The project focuses on processing healthcare data using Azure Databricks and the Medallion Architecture, transforming raw data into structured datasets for reporting and analysis.

## Technologies Used and Where They Are Used

| Technology | Where It Is Used |
|---|---|
| Azure Data Factory (ADF) | Data ingestion and pipeline orchestration. |
| Azure Databricks | Running notebooks for data processing and transformations. |
| PySpark | Reading, cleaning, validating and transforming healthcare data. |
| SQL | Data querying, aggregations and analytical transformations. |
| Delta Lake | Storing data in Bronze, Silver and Gold layers. |
| Medallion Architecture | Organising data into Bronze, Silver and Gold layers. |
| Databricks SQL Dashboard | Visualising insights from Gold layer datasets. |

## Project Workflow

### Bronze Layer
- Reads raw CSV and Parquet files from the landing layer.
- Validates required columns and data contracts.
- Adds ingestion timestamps and metadata.
- Stores data in Bronze Delta tables.

### Silver Layer
- Cleans and validates the data.
- Supports full, append and merge loading strategies.
- Maintains insert and update timestamps.
- Performs row-count validations.

### Gold Layer
Creates business-ready datasets for reporting and analysis.

| Notebook | Description |
|---|---|
| `NB_patient_360.ipynb` | Combines patient information with related healthcare data. |
| `NB_hospital_daily_summary.ipynb` | Generates daily hospital-level statistics. |
| `NB_lab_test_trends.ipynb` | Analyses monthly laboratory test trends. |

### Additional Notebook
- `preparecalendartable.ipynb` – Creates the calendar dimension used for date-based analysis.

## Repository Structure

```text
databrickscaresync/
├── landingtobronze.ipynb
├── bronzetosilver.ipynb
├── preparecalendartable.ipynb
└── gold/
    ├── NB_hospital_daily_summary.ipynb
    ├── NB_lab_test_trends.ipynb
    ├── NB_patient_360.ipynb
    ├── sttm_silver_to_gold.xlsx
    └── CareSync Gold Insights.lvdash.json
```

## Learning Outcomes

- Working with Azure Databricks.
- Understanding Medallion Architecture.
- Data ingestion and transformation using PySpark.
- Implementing full, append and merge operations.
- Creating analytical datasets using SQL and PySpark.
- Understanding data pipeline orchestration.

Shally Ujjwal
