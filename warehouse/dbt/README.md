# The dbt project for the warehouse

Transformations in the warehouse, and the models for metrics, are managed by this dbt project. It covers:

- normalizing the staging layer
- marts in a star schema (`dim_*`, `fact_sales`)
- models serving metrics to executives
- definitions for the semantic layer, with metrics that can be reused
- tests, docs, and generating the lineage graph
- metadata for governance, so promotion is controlled

## How the project is laid out

- `models/sources.yml` declares the source tables, `staging.*`
- `models/staging/` holds staging models that are standardized
- `models/marts/` holds the dimensions of the star schema and the fact model
- `models/metrics/` holds aggregate models that serve metrics
- `models/semantic/` holds the semantic model and the contracts for metrics
- `models/exposures.yml` maps dashboards to owners, for lineage
- `snapshots/` holds snapshots of SCD2 history (customer)
- `macros/` holds the surrogate key and custom macros for data-quality tests
- `selectors.yml` holds governance selectors for CI/CD and for promotion

## Running locally

```bash
pip install -r requirements-dbt.txt
cp warehouse/dbt/profiles/profiles.yml.example warehouse/dbt/profiles/profiles.yml
dbt deps --project-dir warehouse/dbt --profiles-dir warehouse/dbt/profiles
dbt build --project-dir warehouse/dbt --profiles-dir warehouse/dbt/profiles --target dev
dbt docs generate --project-dir warehouse/dbt --profiles-dir warehouse/dbt/profiles --target dev
dbt source freshness --project-dir warehouse/dbt --profiles-dir warehouse/dbt/profiles --target dev
dbt snapshot --project-dir warehouse/dbt --profiles-dir warehouse/dbt/profiles --target dev
```

Through Make, the same work is:

```bash
make dbt-build DBT_TARGET=dev
make dbt-docs DBT_TARGET=dev
make dbt-source-freshness DBT_TARGET=dev
make dbt-slim-ci DBT_TARGET=dev
make dbt-phase2-gate DBT_TARGET=dev
make dbt-governance-validate
```

## Lineage, and documentation

To produce the docs of models and the lineage graph:

```bash
dbt docs generate --project-dir warehouse/dbt --profiles-dir warehouse/dbt/profiles --target dev
dbt docs serve --project-dir warehouse/dbt --profiles-dir warehouse/dbt/profiles
```

## Discipline for deployment

- In CI/CD, `dbt build` gives gates that run and test.
- Scope for governance is enforced with `--selector phase2_governed_models`.
- Source freshness should be validated ahead of promotion.
- Contracts for semantics and exposures are validated in CI with `make dbt-governance-validate`.
- Promotion goes by target environment (`dev`, `stage`, `prod`), each with credentials that are isolated.
- Keep the `manifest.json` that is generated as an artifact of deployment, so things can be traced.
