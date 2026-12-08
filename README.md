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
