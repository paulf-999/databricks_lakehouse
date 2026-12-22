# 🧱 databricks_lakehouse

For anyone reading or working on this learning project: what it is, how to set it up and where to find its docs.

It will be a small Databricks lakehouse on AWS, built to learn the platform and explain it in interviews. A lakehouse keeps data as open table files in cloud storage, with Databricks providing the compute and governance on top.

**Status:** in planning, with no lakehouse code yet. The [to-do list](docs/plans/2026_12_18_databricks_lakehouse_todos.md) tracks what's done and what's next.

## 🚀 Setup

These steps need Linux, macOS or WSL on Windows, because the repo's scripts use bash:

1. Clone the repo and move into it:

   ```bash
   git clone https://github.com/paulf-999/databricks_lakehouse.git
   cd databricks_lakehouse
   ```

2. Create and activate a virtualenv, as [Virtualenv setup](docs/virtualenv_setup.md) explains, so packages stay out of your system Python.
3. Run `make deps` to install the requirements and git hooks.
4. Run `make test` to check everything works.

## 📚 Docs

| Doc | What it covers |
|---|---|
| 🗺️ [Lakehouse plan](docs/plans/2026_12_18_databricks_lakehouse_plan.md) | The design, the build phases and the key terms |
| 🧊 [Delta or Iceberg decision](docs/decisions/2026_12_18_adr_delta_vs_iceberg.md) | Which table format is proposed for the lakehouse, and why |
| ⚖️ [Databricks versus Snowflake](docs/reference/2026_12_18_databricks_vs_snowflake.md) | The pros and cons of each platform |
| 🤝 [Contributing](.github/CONTRIBUTING.md) | The branch, commit and pull request rules |
