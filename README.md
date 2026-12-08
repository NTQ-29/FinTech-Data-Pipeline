```mermaid
flowchart LR
    A["Source exports (CSV, XLSX, SFTP deliveries)"] --> B["Raw landing storage"]
    S["Synthetic payment authorization events"] --> K["Apache Kafka"]
    K --> H["Stream consumer (validate and archive)"]
    H --> B
    H -.-> T["Proposed live metrics (approval rate, consumer lag)"]
    B --> C["Parquet"]
    C --> D["Staging (DuckDB or cloud warehouse)"]
    D --> E["dbt transformations"]
    E --> F["Analytical data marts"]
```

# Legacy Data Pipeline

An end-to-end data pipeline that turns legacy file exports and streaming data into analytics-ready
data marts. It preserves source files, standardizes data in Parquet, and uses
automated tests and reconciliation reports to verify data across pipeline stages.

## Architecture

```mermaid
flowchart LR
    A["Source exports (CSV, XLSX, SFTP deliveries)"] --> B["Raw landing storage"]
    B --> C["Parquet"]
    C --> D["Staging (DuckDB or cloud warehouse)"]
    D --> E["dbt transformations"]
    E --> F["Analytical data marts"]
```

| Stage | What it does |
| --- | --- |
| **Ingestion** | Lands CSV and XLSX files, including exports delivered over SFTP, and preserves them as received. |
| **Standardization** | Converts source data to Parquet for column-oriented storage and efficient analytical queries. |
| **Staging** | Loads Parquet data into a staging layer in DuckDB or a cloud data warehouse. |
| **Transformation** | Uses dbt models to transform staged data into analytical data marts. |

## Data Quality and Reconciliation

- **Data quality tests** run through dbt to validate modeled data.
- **Reconciliation reports** compare data across pipeline stages to surface discrepancies between source exports and downstream outputs.

## Orchestration and Reliability

- **Prefect** schedules pipeline runs and manages dependencies between workflow steps.
- **Automated alerts** flag workflow failures and data validation results that breach configured thresholds.

## Infrastructure and Deployment

- **Terraform** provisions and manages cloud infrastructure as code.
- **CI/CD workflows** automate validation and deployment for infrastructure and dbt changes.
