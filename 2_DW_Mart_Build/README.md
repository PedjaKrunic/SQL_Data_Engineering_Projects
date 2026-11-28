# Data Warehouse & Mart Build: Production ELT Pipeline
An end-to-end batch data engineering project that loads job posting CSV files from Google Cloud Storage into a DuckDB Data Warehouse, then transforms the data into three analytical Data Marts. The project demonstrates dimensional modeling, SQL transformations, data aggregation, and incremental data synchronization.

## Project Overview 
**Objective:** Build a Data Warehouse that organizes job posting data and provides a structured foundation for different analytical use cases.

**What I built:**
- **Data Warehouse:** Designed a star schema consisting of fact, dimension and bridge tables.
- **Data Ingestion:** Loaded CSV files from Google Cloud Storage into DuckDB.
- **Data Transformation:** Used SQL to join, aggregate and reshape data into analytical Data Marts.
- **Data Marts:** Created three specialized Data Marts: Flat, Skills and Priority
- **Cloud Deployment:** Developed and tested the pipeline locally, then executed the SQL scripts against a database hosted on MotherDuck.
- **Version Control:** Used Git and GitHub to manage and track changes to SQL scripts.


## Problem & Solution
**Challenge:** Data teams need a single source of truth system - a data warehouse - to enable consistent, reliable analysis across the organization. Additionally, specialized data marts are required to optimize resources by pre-aggregating data for specific business use cases, reducing query complexity and improving performance for common analytical patterns.

**Solution:** I built a batch ELT pipeline that loads the source data into a structured Data Warehouse and transforms it into three Data Marts, each designed for a different analytical purpose.

This approach separates the central data storage layer from the analytical structures built on top of it.


## Tech Stack

| Category | Technology | Purpose |
| --- | --- | --- |
| Database | DuckDB | Data Warehouse and Data Mart Storage |
| Cloud Database | MotherDuck | Cloud hosting and access to the database |
| Language | SQL | Table creation, data loading and tranformations |
| Source Storage | Google Cloud Storage | Hosting source CSV files |
| Development | VS Code | Writing and managing SQL scripts |
| Execution | DuckDB CLI | Executing SQL scripts |
| Version Control | Git & GitHub | Tracking and managing code changes |

**Data Modeling:** Star Schema, fact tables, dimension tables and bridge tables.

## 📁 Repository Structure

```
2_WH_Mart_Build/
├── 01_create_tables_dw.sql        # Star schema DDL
├── 02_load_schema_dw.sql          # GCS data extraction & loading
├── 03_create_flat_mart.sql        # Denormalized flat mart
├── 04_create_skills_mart.sql      # Skills demand mart
├── 05_create_priority_mart.sql    # Priority roles mart
├── 06_update_priority_mart.sql    # Priority mart incremental update (MERGE)
├── build_dw_marts.sql             # Master SQL build script
└── README.md                       # You are here
```

## 🏗️ Pipeline Architecture
![Data Pipeline Architecture](/images/Data%20Pipeline%20Architecture.drawio.png)

The pipeline follows an ELT (Extract, Load, Transform) approach:
- **Extract**: Read source CSV files from Google Cloud Storage.
- **Load**: Load the source data into the Data Warehouse tables using DuckDB.
- **Transform**: Use SQL transformations to build three analytical Data Marts.

The pipeline is executed through a master SQL script that runs the individual scripts in the correct order.

### Data Warehouse
The data warehouse implements a **star schema** with four core tables: 
- `company_dim` - stores company information, 
- `skills_dim` - stores skill names and categories, 
- `job_postings_fact` - stores job posting information,
- `skills_job_dim` - Connects job postings with their required skills through a many-to-many relationship.

![Data Warehouse Schema](/images/star_schema_job_analysis.png)

- **SQL Files:**
    - [`01_create_tables_dw.sql`](/2_DW_Mart_Build/01_create_tables_dw.sql) - Defines star schema with 4 core tables and defines their relationships
    - [`02_load_schema_dw.sql`](/2_DW_Mart_Build/02_load_schema_dw.sql) - Extracts CSVs from GCS and loads the data into warehouse tables

- **Purpose:** Provides a central, structured source of data for analytical queries.
- **Grain:** One row per job posting in the fact table (`job_postings_fact`)

### Flat Mart
A denormalized Data Mart that combines job posting information with company and skill details into a single table.

![Flat Mart Schema](/images/Flat%20Mart%20Schema.drawio.png)

- **SQL File:** [`03_create_flat_mart.sql`](/2_DW_Mart_Build/03_create_flat_mart.sql) - Joins the Data Warehouse tables and creates a flattened representation of job postings, including skills and their types.
- **Purpose:** - Simplifies ad-hoc queries by bringing related information together in one table.
- **Grain:** - One row per job posting with all dimensions joined.

### Skills Mart
A Data Mart designed for analyzing skill demand over time.

![Skills Mart Schema](/images/Skills%20Mart.drawio.png)

- **SQL File:** [`04_create_skills_mart.sql`](/2_DW_Mart_Build/04_create_skills_mart.sql) - Creates the skill dimension, monthly date dimension, and monthly skill demand fact table.
- **Purpose:** Enables analysis of skill demand across different months and job categories.
- **Grain:** One row per `skill_id`, `month_start_date` and `job_title_short`
- **Key Features:** 
    - Monthly aggregation of job postings by skill and job category.
    - Metrics for total postings, remote postings, health insurance postings, and postings without a degree requirement.
    - Additive measures that can be aggregated across supported dimensions.

### Priority Mart
A Data Mart designed to track selected job roles and their priority levels.

- **SQL Files:**
    - [`05_create_priority_mart.sql`](/2_DW_Mart_Build/05_create_priority_mart.sql) - Initial build of priority roles and jobs snapshot
    - [`06_update_priority_mart.sql`](/2_DW_Mart_Build/06_update_priority_mart.sql) - Updates role priorities and synchronizes the job snapshot using a MERGE statement.

- **Purpose:** Tracks selected job roles according to configurable priority levels and stores their corresponding job postings.
- **Grain:** One row per job posting in `priority_jobs_snapshot`.
- **Key Features:**
    - Configurable priority levels for selected job roles.
    - **MERGE** operations to insert new records, update changed priority levels, and delete records no longer present in the source.
    - **CURRENT_TIMESTAMP** to record when a snapshot record was created or updated.

## Data Engineering Skills Demonstrated

### ELT Pipeline Development

- **Extract:** Read CSV files from Google Cloud Storage using DuckDB's `read_csv()` function.
- **Load:** Load source data into fact, dimension, and bridge tables using `INSERT INTO ... SELECT`.
- **Transform:** Use SQL joins, CTEs, aggregations, date functions, and conditional logic to build analytical Data Marts.
- **Data Synchronization:** Use MERGE INTO to synchronize the Priority Mart with its source data.
- **Orchestration:** Master SQL script ([`build_dw_marts.sql`](/2_DW_Mart_Build/build_dw_marts.sql)) for automated pipeline execution.

### Dimensional Modeling
- **Star Schema Design:** Fact table (`job_postings_fact`) with dimension tables (`company_dim`, `skills_dim`)
- **Bridge Tables:** Many-to-many relationship handling (`skills_job_dim`)
- **Grain Definition:** Define the level of detail stored in each fact table.
- **Additive Measures:** Use counts and sums that can be aggregated across relevant dimensions.
- **Data Marts:** Create separate analytical structures for different reporting and analysis needs. 

### SQL Advanced Techniques
- **DDL Operations:** `CREATE TABLE`, `DROP TABLE`, `CREATE SCHEMA` for database structure management.
- **DML Operations:** `INSERT INTO ... SELECT` with explicit column mapping from CSV sources
- **MERGE Operations:** Incremental updates using `MERGE INTO` with `WHEN MATCHED`, `WHEN NOT MATCHED` and `WHEN NOT MATCHED BY SOURCE` to synchronize records.
- **CTEs:** Use Common Table Expressions to organize complex queries and intermediate transformations.
- **Joins:** Combine data from fact, dimension, and bridge tables.
- **Aggregations:** Use `COUNT`, SUM`, and `ARRAY_AGG` to summarize and reshape data.
- **Nested Data Structures:** Use `STRUCT_PACK` to organize skill information into structured arrays.
- **Date Functions:** Use `DATE_TRUNC('month')`, `EXTRACT(quarter)` to create monthly and quarterly date attributes.
- **Conditional Logic:** `CASE WHEN` conversions for aggregating flags (remote, health insurance, no degree)
- **Schema Organization:** Separate schemas (`flat_mart`, `skills_mart`, `priority_mart`) for logical separation


## Development & Deployment
The project was initially developed and executed locally using DuckDB. After completing the local development, I created a database on MotherDuck and executed the pipeline scripts against it through the DuckDB CLI.

**Local execution:**
```
duckdb dw_marts.duckdb -c ".read build_dw_marts.sql"
```

**MotherDuck database creation:**
```
duckdb md:
CREATE DATABASE dw_marts;
```

**Pipeline execution on MotherDuck:**
```
duckdb md:dw_marts -c ".read build_dw_marts.sql"
```

Git and GitHub were used throughout development to manage SQL scripts and track changes.


## Project Scope & Limitations
This project demonstrates an end-to-end batch ELT workflow and several core Data Engineering concepts. It is a learning and portfolio project rather than a fully productionized data platform.

The implementation focuses on SQL-based ingestion, dimensional modeling, transformations, and Data Mart creation. It does not include a dedicated orchestration platform, automated monitoring, or a comprehensive automated data testing framework.
