---
layout: default
title: Live Demo
---

# Live demo

This page is where a deployed sample instance can be linked, for instance one running on the AWS Free Tier.

<section class="card">
  <p>
    <a class="btn" data-live-demo-link href="#">Demo on the AWS Free Tier</a>
  </p>
  <p class="status-note" data-live-demo-status></p>
</section>

## Setting the demo URL

The URL of the live demo is configured in:

- `docs-site/_config.yml`, key `live_demo_url`

Pushing to the default branch afterwards redeploys Pages.

## Overriding it temporarily (no commit)

During previews or incident drills, add `?demo=<url>` to the URL of this page.

For instance:

```text
https://<org>.github.io/<repo>/live-demo/?demo=https://<your-ec2-or-lightsail-host>
```

The value is kept in the browser's local storage and used until it is cleared.

## Deploying on the AWS Free Tier

- Run a sample dashboard or API on a `t2.micro` or `t3.micro` instance.
- Limit inbound traffic using a security group, and serve over TLS.
- Use only sample data that is not sensitive, and never put secrets in demo payloads.
