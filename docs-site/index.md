---
layout: default
title: Home
---

# Documentation home

<section class="hero">
  <p>
    Docs for the sales lakehouse that you can click through. This site covers the architecture,
    the API of each script, steps for a quick first setup, and a link to the live demo.
  </p>
  <p>
    The source code, the pipelines and the infrastructure stay in the main repository:
    <a href="{{ site.repository_url }}">{{ site.repository_url }}</a>
  </p>
</section>

## Where to begin

<section class="grid grid-3">
  <article class="card">
    <h3>Architecture</h3>
    <p>See the architecture diagram, kept as a Draw.io file, and what each layer is responsible for.</p>
    <a class="btn" href="{{ '/architecture/' | relative_url }}">See the architecture</a>
  </article>
  <article class="card">
    <h3>Script API</h3>
    <p>Check the command-line contracts of the scripts for CI, data quality and benchmarks.</p>
    <a class="btn" href="{{ '/api-reference/' | relative_url }}">See the script API</a>
  </article>
  <article class="card">
    <h3>Quickstart</h3>
    <p>A hands-on setup, with screenshots, for running locally and for the validation checks.</p>
    <a class="btn" href="{{ '/quickstart/' | relative_url }}">Go to the quickstart</a>
  </article>
</section>

## Live demo

<section class="card">
  <p>Open a deployed sample environment if one is running.</p>
  <p>
    <a class="btn" data-live-demo-link href="#">Demo on the AWS Free Tier</a>
  </p>
  <p class="status-note" data-live-demo-status></p>
</section>

## Other docs in the repository

- [The architecture in depth]({{ site.repository_url }}/blob/{{ site.docs_default_branch }}/docs/architecture.md)
- [Quality gates in CI/CD]({{ site.repository_url }}/blob/{{ site.docs_default_branch }}/docs/ci-cd.md)
- [Guide to federated queries]({{ site.repository_url }}/blob/{{ site.docs_default_branch }}/docs/federated-querying.md)
- [Benchmarks of performance]({{ site.repository_url }}/blob/{{ site.docs_default_branch }}/perf/README.md)
