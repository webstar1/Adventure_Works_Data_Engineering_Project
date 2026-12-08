# AdventureWorks Data Engineering Project

An end-to-end cloud data engineering project that uses the AdventureWorks dataset to build a **medallion architecture on Microsoft Azure**. The project demonstrates a data pipeline from raw CSV files to a curated, query-ready gold layer, using Azure Data Factory, Azure Data Lake Storage, Azure Databricks, and Azure Synapse Analytics.

## Project goals and outcome

The goal was to organize source data into bronze, silver, and gold layers and prepare the resulting data for downstream analytics. The project:

- Ingests the source CSV files from this repository's `Data/` folder into the Azure Data Lake bronze layer with Azure Data Factory.
- Uses an Azure Databricks notebook to transform data for the silver layer.
- Uses Azure Synapse SQL scripts to create the gold schema, expose silver-layer data through views, and create an external table in the gold layer.
- Produces a gold-layer table that can be queried in Synapse or used as a source for Power BI.

## Architecture and data flow

```text
AdventureWorks CSV files
        │
        ▼
Azure Data Factory ingestion
        │
        ▼
Azure Data Lake Storage — Bronze (raw data)
        │
        ▼
Azure Databricks — Silver (transformed data)
        │
        ▼
Azure Synapse Analytics — Gold
  awdatabase → gold schema → views → external table
        │
        ▼
SQL analytics / Power BI
```

## Repository contents

| Path | Contents |
| --- | --- |
| `Data/` | AdventureWorks source CSV files, including calendar, customer, product, returns, sales (2015–2017), and territory data. These are the files used as the input for ingestion. |
| `Databricks/silver_layer.ipynb` | Azure Databricks notebook for the silver-layer transformations. |
| `Azure Synapse/Create Schema.sql` | SQL script to create the `gold` schema in the `awdatabase` database. |
| `Azure Synapse/Create Views Gold.sql` | SQL script to create gold-layer views over the silver-layer data. |
| `Azure Synapse/Create External Table.sql` | SQL script to create an external table stored in the gold layer for querying and reporting. |

## Technologies demonstrated

- **Microsoft Azure** — cloud data platform
- **Azure Data Lake Storage** — medallion storage layers
- **Azure Data Factory** — source-data ingestion
- **Azure Databricks** — silver-layer transformations
- **Azure Synapse Analytics** — SQL schema, views, and external table
- **SQL and Python/PySpark** — data preparation and analytics workflow
- **Power BI** — downstream reporting target

## Implementation sequence

1. Create the data lake and establish bronze, silver, and gold storage layers.
2. Configure Azure Data Factory to copy the CSV files from `Data/` into bronze.
3. Run `Databricks/silver_layer.ipynb` to apply the silver-layer transformations.
4. In Azure Synapse, create the `awdatabase` database, then run the SQL scripts in `Azure Synapse/` to set up the gold schema, views, and external table.
5. Query the gold-layer output in Synapse or connect it to Power BI.

> **Note:** This repository contains the source data, Databricks notebook, and Synapse SQL scripts. Azure resource provisioning, Data Factory pipeline configuration, workspace-specific connection details, and credentials are environment-specific and are not included. Configure these securely in your own Azure environment; do not commit secrets to the repository.
