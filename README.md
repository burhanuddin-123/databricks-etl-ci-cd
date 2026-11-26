# Databricks ETL CI/CD

A GitHub Actions pipeline that **tests an ETL script and, only if the tests pass, deploys it to Databricks** by syncing the repo into Databricks Repos.

```
push to main ─► install deps ─► pytest (quality gate) ─► Databricks CLI ─► create/update /Repos/Production/databricks-etl-pipeline
```

Workflow: [`.github/workflows/etl-script-deployment-to-dbx.yaml`](.github/workflows/etl-script-deployment-to-dbx.yaml)

## The ETL

| File | Role |
|---|---|
| `src/transformations.py` | Pure pandas: flattens nested API JSON and renames columns. Unit-testable without Spark. |
| `src/etl_script.py` | Extract (REST API), call the transform, load into a **Delta table** with Spark (overwrite, so reruns are idempotent). Runs on Databricks. |
| `tests/test_transformations.py` | pytest test for the transform step |

Splitting the transform from the Spark I/O is what lets CI test the logic on a plain runner.

## Setup

Add two repository secrets: `DATABRICKS_HOST` and `DATABRICKS_TOKEN`. Then push to `main`.

Run the tests locally:

```bash
pip install -r requirements.txt
pytest tests/
```

## Notes

- The deploy step is idempotent: it creates the Databricks Repo on first run and fast-forwards it afterwards.
- It uses the legacy `databricks-cli`. Moving to the newer Databricks CLI or Asset Bundles would be the next step.
- The Spark and Delta load only runs inside Databricks. CI covers the transformation logic, not the cloud load.

## License

MIT, see [LICENSE](LICENSE).
