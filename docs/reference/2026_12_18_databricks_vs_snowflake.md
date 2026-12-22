<!-- version: 0.10.0 -->
<!-- created: 2026-12-18 -->
<!-- updated: 2026-12-18 -->
# ⚖️ Databricks versus Snowflake

**Purpose:** Sets out the pros and cons of Databricks over Snowflake, ready to explain in an interview.

This page is the interview prep task from the Databricks lakehouse to-do list, in `2026_12_18_databricks_lakehouse_todos.md`.

---

## 📋 Executive Summary

- 🏠 **Core difference:** Databricks began as an engineering-first lakehouse on open files, while Snowflake began as a SQL-first managed warehouse.
- 🧪 **Databricks wins:** breadth across engineering, streaming and machine learning, plus control over compute.
- 💼 **Snowflake wins:** simplicity, with less to tune and an easier experience for SQL-first analytics teams.
- 🔁 **Narrowing gap:** both now serve Apache Iceberg tables to outside engines, so openness alone no longer separates them.

## 📊 Comparison by theme

Themes are ordered by how much they matter to a SQL-first, dbt-based analytics platform, with the most critical first, and Depends means the choice depends on the team.

| Theme | Importance | Snowflake | Databricks | Best choice |
|---|---|---|---|---|
| 💷 **Cost** | Critical | • **Billing:** one credit-based bill.<br>• **Control:** size and auto-suspend. | • **Billing:** usage plus a cloud bill.<br>• **Control:** tuning cuts ETL cost. | Snowflake |
| 🛡️ **Governance** | Critical | • **Catalogue:** Horizon Catalog.<br>• **Scope:** tables and policies. | • **Catalogue:** Unity Catalog.<br>• **Scope:** tables, files and models. | Even |
| 🧩 **dbt** | Critical | • **Adapter:** dbt-snowflake.<br>• **Runs:** via an orchestrator. | • **Adapter:** dbt-databricks.<br>• **Runs:** as a Databricks job task. | Even |
| 🎛️ **Ease of use** | High | • **Upkeep:** close to zero.<br>• **Scaling:** automatic. | • **Concepts:** clusters and Spark.<br>• **Serverless:** reduces the tuning. | Snowflake |
| 🔓 **Open formats** | High | • **Default:** Snowflake's own format.<br>• **Iceberg:** open to other engines. | • **Default:** Delta.<br>• **Iceberg:** served over a REST API. | Even |
| 🏛️ **Architecture** | High | • **Model:** managed warehouse.<br>• **Storage:** managed by Snowflake. | • **Model:** lakehouse.<br>• **Storage:** your own cloud storage. | Depends |
| 👥 **Users** | Medium | • **Primary:** SQL analysts.<br>• **Also:** analytics engineers. | • **Primary:** data engineers.<br>• **Also:** data scientists. | Depends |
| 🐍 **Languages** | Medium | • **Core:** SQL.<br>• **Python:** through Snowpark. | • **Core:** Python, SQL and Scala.<br>• **Engine:** Apache Spark. | Databricks |
| 🌊 **Streaming** | Medium | • **Ingest:** Snowpipe Streaming.<br>• **Transform:** dynamic tables. | • **Engine:** Structured Streaming.<br>• **Pipelines:** Lakeflow. | Databricks |
| 🤖 **ML** | Low | • **AI functions:** Cortex.<br>• **Models:** Snowpark ML. | • **Tracking:** MLflow.<br>• **Serving:** model serving built in. | Databricks |

## ✅ Pros of Databricks over Snowflake

- 🧪 **One platform:** engineering, streaming, ML and SQL share one workspace.
- 🐍 **Code-first:** Python, SQL and Scala on Spark suit engineering-led teams.
- 🔓 **Open storage:** tables sit in your own storage as Delta or Iceberg files.
- 🎛️ **Compute control:** tuning clusters cuts the cost of heavy, steady ETL.
- 🤖 **ML built in:** MLflow, a feature store and model serving come included.

## ❌ Cons of Databricks compared with Snowflake

- 🧗 **Learning curve:** Spark, clusters and runtimes are extra concepts to learn.
- 🛠️ **More to run:** classic compute needs tuning, though serverless helps.
- 💷 **Less predictable cost:** classic compute means a Databricks and a cloud bill.
- 💼 **Weaker for SQL teams:** Snowflake's near-zero upkeep suits analysts better.
- 🔁 **Shrinking open lead:** Snowflake now opens its Iceberg tables to other engines.

## 🎤 Interview answer

- 🗣️ **Short version:** "Snowflake suits SQL teams, Databricks suits ML and streaming."
- 🧭 **Personal angle:** "I run Snowflake in production and built Databricks to compare."
- 🔓 **Lock-in:** "Both now serve Iceberg, so the format matters more than the vendor."

## 🔗 Sources

- [Databricks: Unity Catalog managed tables for Delta Lake and Apache Iceberg](https://docs.databricks.com/aws/en/tables/managed)
- [Databricks: What is Apache Iceberg in Databricks?](https://docs.databricks.com/aws/en/iceberg/index.md)
- [Snowflake: Iceberg write support from external engines, generally available May 2026](https://docs.snowflake.com/en/release-notes/2026/other/2026-05-26-tables-iceberg-query-using-external-query-engine-snowflake-horizon-writes-ga)
- [LatentView: Databricks vs Snowflake (2026)](https://www.latentview.com/blog/databricks-vs-snowflake-comparison/)
