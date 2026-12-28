# NijamIQ Portfolio

**Live Demo:** <https://deekshithaa-y-m.github.io/NijamIQ/>  
**Live API:** <https://nijamiq-api.onrender.com/docs>  
**License:** [MIT](../../LICENSE)

> **Data privacy note:** All demo examples and fixtures in this repository are **fully synthetic**. Do not enter real personal identifiers, customer records, or confidential datasets on the public demo.

NijamIQ (*Nijam* = truth/reality in Tamil + *IQ*) is a full-stack experiment-analysis and reporting system designed around statistical rigor, transparency, and practical usability.

## Reviewer links

- [Main README](../../README.md)
- [Statistical specification](../statistical-specification.md)
- [Deployment guide (Render + GitHub Pages)](../DEPLOYMENT.md)
- [Technical report](technical-report.md) *(original v1 architecture baseline)*
- [Architecture diagram](architecture.mmd)
- [Simulation notebook](../../notebooks/experimentlens_simulation.ipynb)
- [Synthetic example data](../../data/examples/README.md)
- [Demo script](demo-script.md)
- [Presentation](presentation.html)
- [Personal explanation draft](personal-explanation.md)
- [References](references.md)
- [Historical phase reports](../archive/reports/)

## What is implemented

The authoritative statistical implementation is the typed Python/FastAPI package in `backend/src/experimentlens/`:

- **2-arm binary conversion analysis:** Wilson/Newcombe confidence intervals, two-proportion z-test with Fisher exact fallback, SRM and exclusion-rate gates, power planning (with optional `planned_baseline_rate` for 0% / near-100% edge cases), reliability audits, explicit verdicts, and plain-English explanations.
- **Extended statistical tools:** Continuous metrics (e.g. revenue per user, AOV, latency) via Welch's t-test (summary stats or CSV column), multi-arm A/B/C+ tests with omnibus chi-square + Holm-Bonferroni / Bonferroni / Benjamini-Hochberg correction, and secondary guardrail regression checks.
- **Raw CSV upload (API + UI):** Deduplicates users, checks timezone-aware timestamps, detects cross-group contamination, auto-detects the time window, and auto-fills all form counts.
- **Persistence & anti-peeking:** SQLite history storing runs and pre-generated canonical JSON/HTML reports (downloads never recompute), automatic `look_number` / `prior_looks` tracking with optional strict blocking, and optional `X-API-Key` protection.
- **Frontend:** `index.html` at the repository root is the primary **NijamIQ** dashboard (deployed on GitHub Pages and connected to Render). The original standalone JavaScript calculator is preserved separately at `legacy/index.html` for educational comparison only.

## Verification status

- **CI (GitHub Actions):** All 8 checks green — Python 3.10, 3.11, and 3.12 (`pytest`, `ruff`, `mypy`, package build, `pip-audit`), frontend (Jest, `run-tests.js`, ESLint, TypeScript, accessibility, performance, `npm audit` = 0 vulnerabilities), Docker container build + health smoke test, and GitHub Pages deployment.
- **Live deployment:** Frontend hosted on GitHub Pages; FastAPI Docker container hosted on Render (`https://nijamiq-api.onrender.com/health`).
