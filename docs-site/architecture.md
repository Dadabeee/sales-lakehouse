---
layout: default
title: Architecture
---

# Diagram of the architecture

Here you find the Draw.io source, which can be edited, and a viewer to explore the topology of the platform.

## Viewing it in Draw.io

<section class="card">
  <p>
    <a id="drawio-viewer-link" class="btn" href="#" target="_blank" rel="noopener">
      Explore the diagram
    </a>
    <a id="drawio-source-link" class="btn secondary" href="#" target="_blank" rel="noopener">
      Raw .drawio file
    </a>
  </p>
  <p id="drawio-link-note" class="status-note">
    When the links do not work, configure <code>repository_url</code> in <code>docs-site/_config.yml</code>.
  </p>
</section>

<section class="diagram-wrap">
  <iframe
    id="drawio-embed"
    class="diagram-frame"
    title="Diagram of the sales lakehouse architecture"
    loading="lazy"
  ></iframe>
</section>

## The layers in brief

- Sources and ingestion: streams from POS, eCommerce and CRM arrive through Kafka, alongside feeds of files and APIs in batches.
- Layers of the lakehouse: Bronze holds raw data, Silver cleansed data, and Gold the marts ready for analytics.
- Serving from a warehouse: Postgres locally, and cloud warehouses as targets for BI.
- Federation and observability: Trino runs SQL across stores; monitoring and lineage support operations.

## Keeping the diagram under source control

- The Draw.io file:
  [`docs-site/assets/diagrams/lakehouse-architecture.drawio`]({{ site.repository_url }}/blob/{{ site.docs_default_branch }}/docs-site/assets/diagrams/lakehouse-architecture.drawio)
- Changing it:
  1. Load the file in diagrams.net.
  2. Save your changes into that same `.drawio` file.
  3. Commit, then push, which starts the workflow that deploys Pages.
