<!-- version: 0.13.0 -->
<!-- created: 2026-12-18 -->
<!-- updated: 2026-12-18 -->
# ✅ Databricks lakehouse to-dos

**Purpose:** Tracks the tasks needed to deliver the Databricks lakehouse learning plan.

This list belongs to the parent plan in `2026_12_18_databricks_lakehouse_plan.md`.

---

## 📋 Executive Summary

- 🎯 **Next up:** Phase 1, the medallion build on Databricks Free Edition.
- 🗂️ **Layout:** interview prep, one prerequisites table, then a tasks table per phase.
- ⏱️ **Critical path:** Must and Should tasks total about 6.75 hours, with 6 still to do.
- 🔄 **Status:** the Snowflake comparison, the ADR and the Free Edition check are done.

## 👕 How tasks are rated

Each task has a priority column and two effort columns:

- 🎯 **MoSCoW:** Must, Should, Could or Won't, for how critical the task is to the goal.
- 👕 **Size:** a T-shirt size for how big the task is relative to the others.
- ⏱️ **Claude (hours):** how long Claude would take to do the task, including testing and fixing errors against the live cloud.
  - **Excludes:** your review time, and steps only you can do are marked —.
  - **Off path:** Could tasks aren't estimated, so totals cover the critical path only.

| Size | Meaning |
|---|---|
| 🟢 **XS** | A quick check or decision. |
| 🔵 **S** | One short piece of work. |
| 🟡 **M** | Several connected pieces with some trial and error. |
| 🟠 **L** | A multi-part build that needs testing end to end. |
| 🔴 **XL** | Too big for one task, so split it. |

| MoSCoW | Meaning |
|---|---|
| 🔴 **Must** | The lakehouse or the interview story fails without it. |
| 🟠 **Should** | Adds real value, but the project still works without it. |
| 🟡 **Could** | A nice to have, done only if time allows. |
| ⚪ **Won't** | Out of scope for now. |

## 🎤 Interview prep

These tasks sit outside the phases and total about half an hour.

| Task | MoSCoW | Size | Claude (hours) | Status |
|---|---|---|---|---|
| ⚖️ **Write the pros and cons of Databricks over Snowflake** | Must | S | 0.25 | Done |
| 🗺️ **Draw the architecture diagram for the README** | Should | S | 0.25 | Pending |

## 🧰 Prerequisites

Each prerequisite must be done before its phase starts, and together they total about 1.75 hours.

| Phase | Prerequisite | MoSCoW | Size | Claude (hours) | Status |
|---|---|---|---|---|---|
| 1 | 💷 **Check whether Databricks Free Edition is enough** | Must | XS | 0.25 | Done |
| 1 | 🆓 **Sign up for Databricks Free Edition** | Must | XS | — | Pending |
| 1 | 📁 **Create the Git repo with branch protection, pre-commit hooks and a README skeleton** | Must | S | 0.25 | Pending |
| 1 | 📥 **Choose one real data source** | Must | XS | 0.25 | Pending |
| 2 | 🧪 **Start the 14-day Databricks trial through AWS Marketplace** | Should | XS | 0.25 | Pending |
| 3 | 📝 **Write the Delta or Iceberg ADR** | Must | S | 0.25 | Done |
| 3 | 🔀 **Turn on Iceberg reads for the gold tables** | Should | XS | 0.25 | Pending |
| 4 | 🪟 **Set up a Fabric trial workspace** | Should | XS | 0.25 | Pending |

## 🥇 Phase 1 — Medallion build on Free Edition

These tasks total about 1.75 hours on the critical path.

| Task | MoSCoW | Size | Claude (hours) | Status |
|---|---|---|---|---|
| 📦 **Add an Asset Bundle and deploy it to Free Edition** | Must | S | 0.25 | Pending |
| 🏅 **Build the bronze, silver and gold layers, with dbt for gold** | Must | L | 1.5 | Pending |
| 📊 **Build one dashboard on the gold layer** | Could | S | Off path | Pending |

## 🏗️ Phase 2 — Terraform on AWS

These tasks total about 1.5 hours, need the Phase 1 bundle, and should run within the 14-day trial.

| Task | MoSCoW | Size | Claude (hours) | Status |
|---|---|---|---|---|
| ☁️ **Write Terraform for the S3 buckets, IAM roles and VPC** | Should | M | 0.5 | Pending |
| 🧱 **Write Terraform for the workspace, Unity Catalog and external locations** | Should | M | 0.5 | Pending |
| 📦 **Redeploy the Phase 1 bundle to the new workspace** | Should | S | 0.25 | Pending |
| 🧹 **Run `terraform destroy` and confirm nothing is left billing** | Must | XS | 0.25 | Pending |

## 🔓 Phase 3 — Delta or Iceberg

This task takes about 0.25 hours, and needs a workspace with gold tables running.

| Task | MoSCoW | Size | Claude (hours) | Status |
|---|---|---|---|---|
| 🧊 **Read a gold table from a second engine through the Iceberg interface** | Should | S | 0.25 | Pending |

## 🔁 Phase 4 — Microsoft Fabric

These tasks total about 1 hour on the critical path.

| Task | MoSCoW | Size | Claude (hours) | Status |
|---|---|---|---|---|
| 🔁 **Rebuild the gold layer pattern in Fabric** | Should | M | 1 | Pending |
| 📝 **Write notes on what carries over from Databricks and what differs** | Could | S | Off path | Pending |
