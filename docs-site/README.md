# Docs site (GitHub Pages)

A documentation site built with Jekyll sits in this folder, and GitHub Pages deploys it.

## How deployment works

- Workflow file: `.github/workflows/pages.yml`
- Source folder: `docs-site/`
- Target of the deployment: the `github-pages` environment of GitHub Pages

## Adapting it to your repository

Edit these values in `docs-site/_config.yml`:

- `repository_url`
- `docs_default_branch`, which is normally `main` or `master`
- `live_demo_url`, an endpoint for a demo hosted on AWS (optional)

## Previewing locally (optional)

With Ruby installed locally:

```bash
bundle exec jekyll serve --source docs-site
```

Or, if a container suits you better:

```bash
docker run --rm -it -p 4000:4000 -v "$PWD:/srv/jekyll" jekyll/jekyll:pages \
  jekyll serve --source docs-site --watch --host 0.0.0.0
```
