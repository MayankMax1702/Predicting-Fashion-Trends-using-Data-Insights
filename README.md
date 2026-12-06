# Predicting Fashion Trends using Data Insights

Final-year B.Tech project (Artificial Intelligence & Data Science, Rajasthan Technical University, 2024–25).

We built a data pipeline for a clothing retail business that turns raw sales files into clean, analysis-ready tables and KPIs. The same pipeline was implemented twice, once on **Azure Databricks** and once on **Microsoft Fabric**, using the Medallion Architecture (Bronze → Silver → Gold).

## Architecture

![Pipeline flow chart](Flow%20Chart.png)

```
Raw CSV files (landing)
      │
      ▼
BRONZE   schema applied from a metadata file (data types, primary & unique keys)
         invalid / duplicate records flagged and written to an error log
      │
      ▼
SILVER   cleaning functions in PySpark (dates, datetimes, integers, floats,
         names, phone numbers, emails), stored as Delta tables
      │
      ▼
GOLD     star schema: dimension tables + Fact_Sales and Fact_Exchange_and_Return
         KPI queries for reporting
      │
      ▼
Power BI dashboards (seasonal and product sales trends)
```

The pipeline is **metadata-driven**: a schema file lists each source file's columns, target data types, primary key and unique-key combination. The Bronze notebooks read this file and build the schema at runtime, so a new source file can be added without changing code.

## Datasets

Eight retail datasets: customers, products, stores, invoices, invoice items, returns, exchanges, and a date calendar with seasons and events.
The data is synthetic (generated for this project, no real customers) and is included in the `data/` folder, together with the schema/metadata file `data/Schema_Data/Retail_Schema.csv` used by the Bronze layer.

## KPIs (Gold layer)

- Total revenue by season
- Sales growth rate (year-over-year)
- Average transaction value by store
- Top 10 best-selling products by quantity
- Product category performance by season
- Gross margin by product
- Customer lifetime value (CLV)
- Customer retention rate
- Return rate by product category
- Holiday season sales

## Power BI dashboards

The Gold tables feed a Power BI report with pages for sales, products, stores and returns.

**Sales overview**: year-to-date and month-to-date sales, retention, top store and the monthly sales trend across seasons.

![Sales overview dashboard](images/dashboard_sales_overview.png)

**Product performance**: best and worst sellers, sales by discount level and gross margin by category.

![Product performance dashboard](images/dashboard_product_performance.png)

## Repository structure

```
databricks/
  adls_mount.ipynb                     mount ADLS Gen2 container (key read from a secret scope)
  Libraries_And_Path_...ipynb          imports, storage paths, schemas for each layer
  File_Formats_And_Processing_...ipynb schema-builder and file-reading helpers
  Raw_to_Bronze_...ipynb               load raw files, apply schema, error log
  Bronze_To_Silver_...ipynb            cleaning and Delta tables
  Silver_to_Gold_...ipynb              star schema and KPIs
  drop_schemas.ipynb                   reset helper
fabric/
  (same pipeline adapted for a Fabric Lakehouse / OneLake)
data/
  *.csv                                synthetic source data (8 files)
  Schema_Data/Retail_Schema.csv        metadata: columns, data types, primary & unique keys
images/
  dashboard screenshots
tests/
  Transformations.ipynb                cleaning and flagging functions under test
  Unit_Tests.ipynb                     pytest tests for the cleaning logic
```

Notebooks call each other with `%run`, in this order:
`Libraries_And_Path → File_Formats_And_Processing → Raw_to_Bronze → Bronze_To_Silver → Silver_to_Gold`.
Running `Silver_to_Gold` runs the full chain.

## Testing

`tests/Unit_Tests.ipynb` uses **pytest** (parametrized tests) to check:
deletion flag on primary key, deletion flag on duplicate unique keys, Bronze error-log comments, and cleaning of date, datetime, integer, float and string columns.

## Tech stack

Azure Databricks · Microsoft Fabric (Lakehouse, OneLake) · Azure Data Lake Storage Gen2 · PySpark · Spark SQL · Delta Lake · pytest · Power BI

## Running it

1. Upload the CSV files from `data/` and the schema file from `data/Schema_Data/` to your landing folder.
2. **Databricks:** store the storage-account key in a secret scope, fill in the placeholders (`<storage-account-name>`, `<container-name>`, secret scope) in `adls_mount.ipynb` and `Libraries_And_Path_...`, run it once, then run `Silver_to_Gold_...`.
3. **Fabric:** replace `<workspace_id>` and `<lakehouse_id>` in `Libraries_And_Path_...` with your Lakehouse path, then run `Silver_to_Gold_...`.

## Team

Group project by three students. Uploaded to GitHub in December 2026; notebook outputs and credentials have been removed.
