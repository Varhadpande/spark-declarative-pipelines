# Databricks Lakeflow Declarative Pipelines

A learning project on **Lakeflow Declarative Pipelines**, the Databricks framework for building reliable, automated and scalable ETL/ELT pipelines in SQL or Python. It covers streaming tables, materialized views, Delta Live Tables, medallion architecture, the Append Flow and AUTO CDC APIs, expectations, SCD, dimensional modeling, monitoring and governance.

---

## Table of Contents
1. [Overview](#overview)
2. [Setup (Free Edition)](#setup-free-edition)
3. [Core Building Blocks](#core-building-blocks)
4. [Medallion Architecture](#medallion-architecture)
5. [Loading Patterns](#loading-patterns)
6. [Data Quality with Expectations](#data-quality-with-expectations)
7. [Slowly Changing Dimensions](#slowly-changing-dimensions)
8. [Dimensional Modeling](#dimensional-modeling)
9. [Monitoring and Governance](#monitoring-and-governance)
10. [Suggested Repository Structure](#suggested-repository-structure)

---

## Overview
Instead of hand-writing Spark jobs, managing dependencies, scheduling and handling failures, you **declare what the data should look like** and Databricks decides how to produce it. It automatically:
- Determines execution order and tracks dependencies
- Optimizes Spark execution
- Retries failed work
- Applies incremental updates

**Benefits:** less coding, automatic dependency management, built-in orchestration, data quality validation, incremental processing, easy monitoring and better scalability.

## Setup (Free Edition)
The Databricks Free Edition needs no Azure, AWS or GCP account. You can create notebooks, run SQL and Python, build pipelines, work with Delta tables, practice Spark and learn Lakeflow features.

**Typical setup:**
1. Create a workspace.
2. Create a catalog.
3. Create a schema.
4. Create a notebook.
5. Upload sample datasets.
6. Configure compute.

The **Lakeflow code editor** supports SQL and Python with syntax highlighting, error detection, pipeline validation, auto-complete and version management.

## Core Building Blocks

| Object | What it does | Typical use |
|---|---|---|
| **Streaming table** | Continuously ingests only newly arrived records, with no manual refresh | IoT sensors, clickstream, banking transactions, social feeds, market data |
| **Materialized view** | Stores query results physically and refreshes when the source changes | BI, Power BI dashboards, executive reports, frequently used datasets |
| **Delta Live Tables (DLT)** | Managed ETL framework that creates tables, tracks dependencies, handles failures and manages schemas | Declarative pipelines with built-in monitoring and quality enforcement |

A normal SQL view runs its query every time. A materialized view saves the computed result, so queries are faster and cheaper.

## Medallion Architecture
Raw Data → Bronze → Silver → Gold


| Layer | Purpose | Operations |
|---|---|---|
| **Bronze** | Raw data exactly as received (for example daily CSV files) | No transformations, history, audit trail |
| **Silver** | Trusted, validated data | Remove duplicates, handle nulls, validate, standardize, enrich, join datasets |
| **Gold** | Business-ready data | Aggregations, KPIs, fact and dimension tables, reporting datasets for Power BI, Tableau and ML |

## Loading Patterns

### Append Flow API
Continuously appends new records to a destination table. Existing data is never overwritten. For example, 100 records on day 1, plus 20 on day 2, plus 15 on day 3 gives 135 records. It suits transaction logs, event logs, audit records and clickstream data.

### AUTO CDC API
CDC means Change Data Capture. Instead of reprocessing the whole dataset, AUTO CDC applies only the changes: inserts, updates and deletes.

| Change | Example |
|---|---|
| Update | `2 David` → `2 David Kumar` |
| Insert | `3 Alex` |
| Delete | `1 John` |

**Benefits:** faster pipelines, lower compute cost, less data movement and efficient synchronization.

## Data Quality with Expectations
Expectations validate incoming data automatically.

**Common rules:**
Age > 0
Salary > 0
Email IS NOT NULL
Order_Date <= Current_Date

Others include valid email format, unique IDs and accepted category values.

**Actions when a rule fails:**
- Allow valid records
- Drop invalid records
- Quarantine bad records
- Fail the pipeline for critical violations

**Benefits:** better accuracy, early issue detection, more trust in analytics and cleaner datasets.

## Slowly Changing Dimensions

| Type | Behavior | When to use |
|---|---|---|
| **SCD Type 1** | Overwrites the existing value, so no history is kept (Mumbai → Bangalore loses Mumbai) | Historical values don't matter |
| **SCD Type 2** | Keeps full history by inserting a new row instead of updating the old one | History must be preserved |

## Dimensional Modeling
- **Fact table:** measurable metrics (sales amount, quantity, revenue, profit), with numeric values and foreign keys.
- **Dimension table:** descriptive context (customer, product, employee, date, store, region).

| Schema | Design | Pros | Cons |
|---|---|---|---|
| **Star** | Fact table connected directly to dimensions | Simple, fast queries, preferred by BI tools | Some redundancy |
| **Snowflake** | Dimensions normalized into related tables | Less redundancy, better storage efficiency | More joins, slightly slower queries |

## Monitoring and Governance

**Monitoring tracks:**
- Pipeline execution status
- Job duration
- Success and failure rates
- Processing latency
- Resource utilization
- Data freshness

**Governance covers:**
- Data access control
- Role-based permissions
- Metadata management
- Data lineage
- Auditing
- Compliance policies
- Version tracking

Together they give better security, regulatory compliance, collaboration and trust in enterprise data.
