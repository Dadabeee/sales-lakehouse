# Benchmarks for performance

Benchmark tooling for the main data jobs, and the outputs from running it, are kept here.

## Benchmark of the Spark ETL

To run it locally:

```bash
make benchmark-etl
```

To pass your own settings:

```bash
make benchmark-etl \
  BENCHMARK_ROWS=10000 \
  BENCHMARK_ITERATIONS=3 \
  BENCHMARK_WARMUP_ITERATIONS=1 \
  BENCHMARK_OUTPUT=perf/results/latest/etl-benchmark.json
```

What the runner does:
- it produces sample transactions,
- it runs `spark/batch/run_pipeline.py`,
- it times the run with `timeit` from Python,
- it samples peak memory (RSS) across the tree of Spark processes,
- it computes throughput of the ETL as `rows/sec`.

Files it writes:
- `perf/results/latest/etl-benchmark.json`, for machines to read
- `perf/results/latest/etl-benchmark.md`, a report for people

A sample benchmark is also run by CI, which uploads these artifacts:
- `perf/results/ci/etl-benchmark.json`
- `perf/results/ci/etl-benchmark.md`
