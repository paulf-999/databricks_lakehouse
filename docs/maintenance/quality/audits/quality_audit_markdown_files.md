# 📊 Markdown Quality Audit

For maintainers of this template: how good each markdown doc is, scored out of 10.

- **Kept accurate by:** [`tests/docs/maintenance/quality/test_quality_audit_markdown_files.py`](../../../../tests/docs/maintenance/quality/test_quality_audit_markdown_files.py), which fails if a tracked doc has no row, a score or grade doesn't match its themes, or Gaps doesn't name a theme below ✅.
- **Scored by:** who gave each row its scores — every row is scored by an independent review in a fresh context, never by the model that wrote the doc.
- **Not scored:** the PR and issue templates, which are forms to fill in rather than docs to read, and this audit, which can't fairly score itself.

## ⭐ Quality by doc

Long doc names are shortened to a label here, to keep the table narrow, and each label links to its doc.

Each doc is scored against [`docs/maintenance/quality/themes/quality_themes_markdown_files.md`](../themes/quality_themes_markdown_files.md).

**Key:**

- ✅ 2 = fully met
- 🟡 1 = partly met
- ❌ 0 = not met
- The score is their total out of 10.

| Doc | Scored by | Core coverage | Leanness | Clarity | Maintainability | Accuracy | Score | Gaps |
|---|---|---|---|---|---|---|---|---|
| | | *Covers reader's tasks* | *Short, no repeats* | *Easy to follow and skim* | *Won't drift* | *Correct today* | | |
| [`CLAUDE.md`](../../../../CLAUDE.md) | Independent review | 🟡 1 | ✅ 2 | ✅ 2 | ✅ 2 | 🟡 1 | **B · 8/10** | Core coverage: no link to the lakehouse plan or to-dos. Accuracy: its comment mentions TODOs that are already filled in. |
| [`.github/CONTRIBUTING.md`](../../../../.github/CONTRIBUTING.md) | Independent review | ✅ 2 | ✅ 2 | ✅ 2 | ✅ 2 | ✅ 2 | **A · 10/10** | — |
| [`README.md`](../../../../README.md) | Independent review | ❌ 0 | ✅ 2 | 🟡 1 | ✅ 2 | 🟡 1 | **D · 6/10** | Core coverage: no audience, setup or links to the docs. Clarity: doesn't explain "lakehouse". Accuracy: reads as if the lakehouse is already built. |
| [`SECURITY.md`](../../../../.github/SECURITY.md) | Independent review | ✅ 2 | ✅ 2 | ✅ 2 | ✅ 2 | ✅ 2 | **A · 10/10** | — |
| [`docs` README](../../../README.md) | Independent review | ✅ 2 | ✅ 2 | ✅ 2 | ✅ 2 | ✅ 2 | **A · 10/10** | — |
| [Branching strategy](../../../git_branching_strategy.md) | Independent review | ✅ 2 | ✅ 2 | ✅ 2 | ✅ 2 | ✅ 2 | **A · 10/10** | — |
| [Markdown rubric](../themes/quality_themes_markdown_files.md) | Independent review | ✅ 2 | ✅ 2 | ✅ 2 | ✅ 2 | ✅ 2 | **A · 10/10** | — |
| [Test rubric](../themes/quality_themes_test_files.md) | Independent review | ✅ 2 | ✅ 2 | ✅ 2 | ✅ 2 | ✅ 2 | **A · 10/10** | — |
| [Test maintenance](../../test_maintenance.md) | Independent review | ✅ 2 | ✅ 2 | ✅ 2 | ✅ 2 | ✅ 2 | **A · 10/10** | — |
| [Virtualenv setup](../../../virtualenv_setup.md) | Independent review | ✅ 2 | ✅ 2 | ✅ 2 | ✅ 2 | ✅ 2 | **A · 10/10** | — |
| [`src` README](../../../../src/README.md) | Independent review | ✅ 2 | ✅ 2 | ✅ 2 | ✅ 2 | ✅ 2 | **A · 10/10** | — |
| [`tests` README](../../../../tests/README.md) | Independent review | ✅ 2 | ✅ 2 | ✅ 2 | ✅ 2 | ✅ 2 | **A · 10/10** | — |
| [Global CLAUDE.md](../../../../src/templates/global_claude.md) | Independent review | ✅ 2 | ✅ 2 | ✅ 2 | ✅ 2 | ✅ 2 | **A · 10/10** | — |
| [Tests audit](quality_audit_test_files.md) | Independent review | ✅ 2 | ✅ 2 | ✅ 2 | ✅ 2 | ✅ 2 | **A · 10/10** | — |
| [ADR guide](../../../adr/README.md) | Independent review | ✅ 2 | ✅ 2 | ✅ 2 | ✅ 2 | ✅ 2 | **A · 10/10** | — |
| [ADR log](../../../adr/log/README.md) | Independent review | ✅ 2 | ✅ 2 | ✅ 2 | ✅ 2 | ✅ 2 | **A · 10/10** | — |
| [ADR template](../../../adr/adr_template.md) | Independent review | ✅ 2 | ✅ 2 | ✅ 2 | ✅ 2 | ✅ 2 | **A · 10/10** | — |
| [Delta or Iceberg ADR](../../../decisions/2026_12_18_adr_delta_vs_iceberg.md) | Independent review | 🟡 1 | ✅ 2 | 🟡 1 | ✅ 2 | 🟡 1 | **C · 7/10** | Core coverage: doesn't say who it's for. Clarity: terms such as change data feed aren't explained. Accuracy: names the to-do list without its folder, and reviewers found some Iceberg limits out of date. |
| [Lakehouse plan](../../../plans/2026_12_18_databricks_lakehouse_plan.md) | Independent review | 🟡 1 | ✅ 2 | 🟡 1 | ✅ 2 | 🟡 1 | **C · 7/10** | Core coverage: doesn't say who it's for. Clarity: Kimball, Data Vault and Lakeflow aren't explained. Accuracy: says the README opens with a diagram, but it has none. |
| [Lakehouse to-dos](../../../plans/2026_12_18_databricks_lakehouse_todos.md) | Independent review | 🟡 1 | ✅ 2 | ✅ 2 | 🟡 1 | ✅ 2 | **B · 8/10** | Core coverage: doesn't say who it's for. Maintainability: hand-written hour totals drift when a task changes. |
| [Databricks versus Snowflake](../../../reference/2026_12_18_databricks_vs_snowflake.md) | Independent review | 🟡 1 | ✅ 2 | 🟡 1 | ✅ 2 | 🟡 1 | **C · 7/10** | Core coverage: doesn't say who it's for. Clarity: product names such as Snowpark aren't explained. Accuracy: says Databricks is already built, but the build is pending. |
