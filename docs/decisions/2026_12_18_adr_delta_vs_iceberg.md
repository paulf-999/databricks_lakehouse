<!-- version: 0.1.0 -->
<!-- created: 2026-12-18 -->
<!-- updated: 2026-12-18 -->
# 🧊 ADR: Delta Lake or Apache Iceberg for the lakehouse tables

**Purpose:** Records which table format the Databricks lakehouse uses, and why.

This decision record is a Phase 3 task in the Databricks lakehouse to-do list, in `2026_12_18_databricks_lakehouse_todos.md`.

**Date:** 2026-12-18
**Status:** Proposed — confirmed once the Phase 3 read test passes.

---

## 📋 Executive Summary

- ✅ **Decision:** store every table as Delta, and turn on Iceberg reads for gold.
- 🔓 **Why:** Delta keeps Databricks simple, while Iceberg reads keep gold open.
- 🧪 **Proof:** Phase 3 reads a gold table from a second engine over Iceberg.
- 🔁 **Revisit:** if outside engines need to write, switch gold to managed Iceberg.

## 🧭 Context

- 📄 **Delta Lake:** Databricks' native table format, with full feature support.
- 🧊 **Apache Iceberg:** the open format Snowflake, Trino and Athena all read.
- 🔒 **Lock-in risk:** Delta alone ties the data more closely to Databricks.
- 🆕 **What changed:** Databricks now supports managed Iceberg as well as Delta.

## ⚖️ Options

| Option | Strengths | Weaknesses |
|---|---|---|
| 📄 **Delta only** | • **Native:** every feature works.<br>• **Simple:** no extra setup. | • **Lock-in:** Iceberg engines can't read it.<br>• **Story:** weak on openness. |
| 🧊 **Managed Iceberg** | • **Open:** other engines read and write.<br>• **Exit:** easiest to leave Databricks. | • **Gaps:** no row filters or masks.<br>• **Incremental:** no change data feed. |
| 🔀 **Delta with Iceberg reads** | • **Native:** Delta inside Databricks.<br>• **Open:** Iceberg engines read gold. | • **Read-only:** outside engines can't write.<br>• **Limits:** not for streaming tables. |

## ✅ Decision

- 🔀 **Chosen:** Delta with Iceberg reads, enabled on gold tables only.
- 🥉 **Bronze and silver:** plain Delta, which keeps change data feed for loads.
- 🥇 **Gold:** Delta with Iceberg reads, served over the Unity Catalog Iceberg API.

## 🔍 Consequences

- ✅ **Good:** every Databricks feature works, including row filters and masks.
- ✅ **Good:** Snowflake or Trino can read gold without copying any data.
- ⚠️ **Cost:** outside engines can read gold but can't write to it.
- ⚠️ **Cost:** gold can't be a streaming table or a materialised view.

## 🔁 Review triggers

- ✍️ **Outside writes:** another engine needs to write, so move gold to managed Iceberg.
- 🚪 **Exit:** a move off Databricks is planned, so move every layer to Iceberg.

## 🎤 Interview line

- 🗣️ **Short version:** "Delta inside Databricks, Iceberg at the edge for anyone else."

## 🔗 Sources

- [Databricks: Read Delta tables with Iceberg clients](https://docs.databricks.com/aws/en/delta/uniform)
- [Databricks: What is Apache Iceberg in Databricks?](https://docs.databricks.com/aws/en/iceberg/index.md)
- [Databricks blog: Unity Catalog and the next era of Apache Iceberg](https://databricks.com/blog/unity-catalog-and-next-era-apache-icebergtm)
