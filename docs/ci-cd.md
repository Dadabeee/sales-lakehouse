# Quality gates in CI/CD

## The stages of the CI pipeline

The workflow in GitHub Actions:
- [`ci.yml`](C:/Users/USER/sales-lakehouse/.github/workflows/ci.yml)

Its stages run in this order:
1. The pre-commit checks
2. The lint checks
3. Validation of the dbt slim selection (`state:modified+`)
4. Validation of the dbt governance contracts
5. Validation of the Phase 3 policy artifacts
6. The unit tests
7. The integration test:
   - produces 1,000 transactions that are synthetic
   - runs the batch ETL
   - checks that the Gold outputs are there and hold rows
   - checks that the ETL fails when the data is invalid (a quality gate that fails fast)
8. A benchmark of the ETL on a sample dataset:
   - times several iterations of the Spark ETL
   - records the peak memory of the whole process tree
   - works out the throughput (`rows/sec`)
   - stores a benchmark report in JSON and Markdown as a CI artifact

## Targets in the Makefile

Where they are defined:
- [`Makefile`](C:/Users/USER/sales-lakehouse/Makefile)

The main ones:
- `make init`: sets up a virtualenv and installs the dependencies for CI and development.
- `make precommit`: runs every pre-commit hook.
- `make lint`: runs the Ruff and Black checks.
- `make test-unit`: runs the unit tests.
- `make test-integration`: runs the integration validation from end to end.
- `make benchmark-etl`: benchmarks the ETL and writes the results as JSON and Markdown into `perf/results/`.
- `make ml-train`: trains a sales predictor in PyTorch on the daily revenue data of the Gold layer.
- `make ml-score`: scores examples from the Gold layer with the most recently trained model artifact.
- `make ci`: lint, unit and integration checks together.
- `make airflow-dag-validate`: compiles the Python files of the Airflow DAGs as a check.
- `make dbt-build DBT_TARGET=dev`: runs the dbt models and their tests against a target.
- `make dbt-docs DBT_TARGET=dev`: produces the dbt docs and the lineage artifacts.
- `make dbt-source-freshness DBT_TARGET=dev`: applies the freshness SLAs of the sources.
- `make dbt-phase2-gate DBT_TARGET=dev`: governed build, then freshness, then the docs gate.
- `make dbt-governance-validate`: applies the contract metadata for semantics, exposures and governance.
- `make dbt-slim-ci DBT_TARGET=dev`: works out the dbt slim CI selection from the state.
- `make phase3-policy-validate`: checks the policy artifacts for compaction, scaling, WLM, lifecycle and budget.
- `make compact-lakehouse`: runs the Spark compaction on the Silver and Gold targets.
- `make soda-scan TARGET_ENV=dev`: runs the Soda quality checks and alerts when one fails.
- `make monitoring-up` / `make monitoring-down`: starts or stops the local stack of Prometheus, Grafana and Marquez.

## Running the checks on your machine

```bash
make init
make precommit
make lint
make test-unit
make test-integration
make airflow-dag-validate
```

Or the whole suite at once:

```bash
make ci
```

The operational checks of the data platform, locally:

```bash
pip install -r requirements-dbt.txt
pip install -r requirements-quality.txt
make dbt-build DBT_TARGET=dev
make dbt-source-freshness DBT_TARGET=dev
make dbt-phase2-gate DBT_TARGET=dev
make dbt-governance-validate
make phase3-policy-validate
make soda-scan TARGET_ENV=dev
```

## How this keeps production quality up

- **Static gates**: problems of style and of basic correctness never reach the main line.
- **Unit tests**: they protect the correctness of transformations and the behaviour of schema validation.
- **Integration test**: it shows that the real pipeline pieces work together (generator -> ETL -> Gold).
- **Check that fails fast**: a breach of data quality halts the pipeline before bad data gets to Gold.
- **Same checks as pre-commit**: what developers run locally matches what CI expects, so merges hold fewer surprises.
- **Validating the Airflow DAGs**: syntax regressions in orchestration are caught before a deployment.
- **Discipline in dbt builds**: model tests and consistent lineage are required before promoting an environment.
- **dbt selectors for freshness and governance**: assets that are stale or out of scope are not promoted.
- **Validating dbt governance**: CI requires the contracts on ownership of the semantic layer and exposures.
- **Validating Phase 3 policies**: invalid controls on cost or performance are not deployed.
- **Routing Soda alerts**: incidents of data quality in production get quick feedback.
- **Artifacts with run metadata**: each DAG run leaves a trace that can be audited for incidents and release governance.
- **Benchmark artifacts**: runtime, memory and throughput of the ETL are visible objectively so trends can be followed.
