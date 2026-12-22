<!-- version: 1.0.11 -->
<!-- created: 2026-10-31 -->
<!-- updated: 2026-12-22 -->
# CLAUDE.md — databricks_lakehouse

<!-- Starting point: fill in the TODOs and keep this file lean, since Claude reads all of it every session. Add a line only when Claude repeatedly gets something wrong, and link to .github/CONTRIBUTING.md and docs/ rather than repeating them. -->

## Project

A small Databricks lakehouse on AWS, built to learn the platform and explain it in interviews.

| Task | Command |
|---|---|
| Install requirements and git hooks | `make deps` |
| Run the tests | `make test` |
| Run every check | `pre-commit run --all-files` |

- **Done means:** `make test` and `pre-commit run --all-files` both pass.
- **Conventions:** follow `.github/CONTRIBUTING.md` for branching, commits and PRs.
- **Tests:** score and maintain tests per `docs/maintenance/test_maintenance.md`.
