# System Design Case Studies

System design and AI system design case studies with detailed solutions, alternates, scaling, traps and cloud deployment. Numbers are hypothetical teaching data.

Live site (once GitHub Pages is enabled): https://atharvagondkar.github.io/system-design-case-studies/

## Build locally

```bash
python3 build_site.py --clean
python3 -m http.server -d _site 8080
```

No dependencies. Content lives in `content/*.md` (front matter: title, group, order).

## Publishing

`.github/workflows/pages.yml` builds and deploys on push to `main`.
One-time setup: **Settings → Pages → Source: GitHub Actions**, then re-run the workflow.
