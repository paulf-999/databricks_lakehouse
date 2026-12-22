<!-- version: 0.3.0 -->
<!-- created: 2026-12-18 -->
<!-- updated: 2026-12-18 -->
# 🧱 Databricks lakehouse learning plan

**Purpose:** Sets out how to build a small Databricks lakehouse on AWS, to learn the platform and explain it confidently in interviews.

This is the parent plan, and the to-do list sits alongside it in `2026_12_18_databricks_lakehouse_todos.md`.

---

## 📋 Executive Summary

- 🎯 **Goal:** one small, end-to-end lakehouse that takes five minutes to explain.
- 🥇 **Build first:** the medallion layers and dbt go on Databricks Free Edition, at no cost.
- 🏗️ **Then Terraform:** one apply builds the AWS and Databricks setup in a 14-day trial.
- 🔓 **Table format:** Delta everywhere, with Iceberg reads on gold, as the ADR records.
- 🔁 **Follow-on:** the same pattern is repeated in Microsoft Fabric.

## 🧠 Key terms

| Term | Meaning |
|---|---|
| 🏠 **Lakehouse** | Data stays as open table files in cloud storage, with Databricks providing compute and governance on top. |
| 🥉 **Medallion** | Three layers: bronze holds raw data, silver holds cleaned data and gold holds business-ready data. |
| 🛡️ **Unity Catalog** | Databricks' governance layer for permissions, lineage and finding tables. |
| 📦 **Asset Bundles** | YAML files in the repo that define jobs and pipelines, deployed with one command that is safe to re-run. |
| 📄 **Delta Lake / Iceberg** | Open table formats that add transactions and versioning to Parquet files, with Delta native to Databricks. |
| 🆓 **Free Edition** | A free, serverless-only Databricks workspace with usage limits and no account console. |
| 📝 **ADR** | An architecture decision record: a short note of one decision, the options considered and why. |

## 🗺️ Phases

| Phase | Goal | Outputs |
|---|---|---|
| 🥇 **1. Medallion build** | Take one real data source through bronze, silver and gold on Free Edition. | Repo, bundle, ingest job, dbt star schema and one dashboard. |
| 🏗️ **2. Terraform on AWS** | Rebuild the platform on your own AWS account with Terraform, in a trial. | AWS and Databricks Terraform, the bundle redeployed, then a full teardown. |
| 🔓 **3. Delta or Iceberg** | Prove the ADR by reading gold from a second engine. | A passing read test and the ADR marked accepted. |
| 🔁 **4. Microsoft Fabric** | Rebuild the gold layer pattern in Fabric. | Notes on what carries over and what differs. |

## 🏗️ Terraform scope

Phase 2 uses two Terraform providers, each kept in its own module:

- ☁️ **AWS storage:** S3 buckets for landing data and Unity Catalog storage.
- 🔐 **AWS access:** IAM roles that let Databricks reach the account and the buckets.
- 🌐 **AWS network:** the VPC, subnets and NAT gateway a classic workspace needs.
- 🧱 **Databricks provider:** the workspace, Unity Catalog metastore and external locations.
- 🧹 **Teardown:** `terraform destroy` removes all of it, including the billable NAT gateway.

## 🏛️ Design overview

Data moves through the lakehouse in these steps, with Unity Catalog governing every layer:

1. Source files land in a Unity Catalog volume on Free Edition, and in S3 from Phase 2.
2. Bronze ingests them as they landed, using Auto Loader (Databricks' incremental file loader) and adding audit columns.
3. Silver cleans, deduplicates and conforms them to one row per customer, transaction or other entity.
4. Gold uses dbt to build facts and dimensions as a star schema.
5. A Databricks SQL dashboard reads from gold.

The layers map closely onto the dbt layers already used at work:

| Medallion layer | dbt equivalent | Modelling |
|---|---|---|
| 🥉 **Bronze** | Staging | None, as the data is kept as it landed. |
| 🥈 **Silver** | Base | Conformed entities, with Data Vault an option. |
| 🥇 **Gold** | Mart and publication | Kimball facts and dimensions in a star schema. |

## 🔓 Delta versus Iceberg

- ✅ **Decision:** Delta for every table, with Iceberg reads turned on for gold.
- 📝 **Record:** the reasoning sits in `2026_12_18_adr_delta_vs_iceberg.md`.

## 🎤 Interview story

- 🗺️ **Diagram:** the README opens with one architecture diagram to walk through.
- 📝 **ADRs:** one per major decision, such as Delta or Iceberg and dbt over Lakeflow.
- 🔁 **Repeatability:** the same bundle deploys to Free Edition and to the Terraform workspace.
- ⏱️ **Walkthrough:** practise five minutes from source to dashboard, then go deep.

## ⚠️ Risks and assumptions

- 💷 **Free Edition:** fine for Phase 1, but it can't use your own S3 or run Terraform.
- 🧪 **Trial:** start it only when ready to finish Phase 2 within the 14 days.
- 💸 **AWS charges:** the VPC and NAT gateway are billed by AWS, even after the trial.
- 🔐 **Secrets:** keep credentials out of the repo, with `.env` listed in `.gitignore`.
- 🧊 **Iceberg test:** may need the trial workspace if Free Edition blocks outside engines.
