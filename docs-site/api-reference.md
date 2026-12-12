---
layout: default
title: Script API Reference
---

# Reference for the script API

This page is the command contract for the main custom scripts run in CI/CD and in local operations.

<p>
  <label for="api-filter"><strong>Search the scripts</strong></label><br>
  <input id="api-filter" class="input" type="text" placeholder="A script name, a flag or an area (dbt/soda/benchmark)">
</p>

<div class="table-wrap">
  <table>
    <thead>
      <tr>
        <th>Example</th>
        <th>Script</th>
        <th>Flags often used</th>
        <th>What it does</th>
      </tr>
    </thead>
    <tbody>
      <tr data-api-row data-search="benchmark etl runtime memory throughput rows iterations">
        <td><code>python scripts/benchmark_etl.py --rows 5000 --iterations 3</code></td>
        <td><code>scripts/benchmark_etl.py</code></td>
        <td><code>--rows</code>, <code>--iterations</code>, <code>--warmup-iterations</code>, <code>--output</code></td>
        <td>Measures the runtime, peak RSS memory and throughput of the generator together with the Spark batch ETL.</td>
      </tr>
      <tr data-api-row data-search="integration test spark gold rows fail fast">
        <td><code>python scripts/ci_integration_test.py --rows 1000</code></td>
        <td><code>scripts/ci_integration_test.py</code></td>
        <td><code>--rows</code></td>
        <td>Checks generator, ETL and Gold from end to end, with a negative test that must fail fast.</td>
      </tr>
      <tr data-api-row data-search="dbt slim ci state modified profiles selector">
        <td><code>python scripts/dbt_slim_ci.py --target dev</code></td>
        <td><code>scripts/dbt_slim_ci.py</code></td>
        <td><code>--project-dir</code>, <code>--profiles-dir</code>, <code>--state-dir</code>, <code>--baseline-ref</code></td>
        <td>Produces the dbt state and works out the slim selection of changed models in CI.</td>
      </tr>
      <tr data-api-row data-search="soda quality checks alerts webhook sns target">
        <td><code>python scripts/run_soda_scan.py --checks quality/soda/checks/gold_quality.yml</code></td>
        <td><code>scripts/run_soda_scan.py</code></td>
        <td><code>--configuration</code>, <code>--checks</code>, <code>--target</code>, <code>--data-source</code></td>
        <td>Executes the Soda checks and sends failures to the webhook or SNS integrations.</td>
      </tr>
      <tr data-api-row data-search="dbt governance semantic exposures contracts validation">
        <td><code>python scripts/validate_dbt_governance.py --repo-root .</code></td>
        <td><code>scripts/validate_dbt_governance.py</code></td>
        <td><code>--repo-root</code></td>
        <td>Checks the semantic and governance contracts of dbt for assets that are owned, tagged and exposed.</td>
      </tr>
      <tr data-api-row data-search="phase3 policy spark redshift s3 budget log retention">
        <td><code>python scripts/validate_phase3_policies.py --repo-root .</code></td>
        <td><code>scripts/validate_phase3_policies.py</code></td>
        <td><code>--repo-root</code></td>
        <td>Checks the JSON policy artifacts of Phase 3 that control performance and cost.</td>
      </tr>
    </tbody>
  </table>
</div>

<p id="api-filter-empty" class="status-note warn" style="display:none;">
  The filter matches no script.
</p>

## Suggested entry points

- Quality and tests on your machine: `make lint`, `make test`, `make benchmark-etl`
- Checks for operations: `make dbt-governance-validate`, `make phase3-policy-validate`, `make soda-scan`
- How CI is implemented: `.github/workflows/ci.yml`
