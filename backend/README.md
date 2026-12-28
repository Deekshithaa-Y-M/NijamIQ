# NijamIQ Backend (`experimentlens` package)

> **Data privacy notice:** Do **not** submit personal identifiers, customer records, or confidential datasets to a public/unauthenticated deployment. Raw CSV rows are parsed in memory and never stored row-by-row, while analysis summaries, request configurations, and generated JSON/HTML reports are saved in SQLite (`EXPERIMENTLENS_DB_PATH`).

This package powers the **NijamIQ** statistical analysis API (internal Python package name: `experimentlens`, kept for compatibility with existing imports, tests, and environment variables). It implements:

- The Version 1 two-arm binary experiment contract in [`../docs/statistical-specification.md`](../docs/statistical-specification.md) (Wilson/Newcombe intervals, two-proportion z-test with Fisher exact fallback, SRM checks, power planning with optional `planned_baseline_rate`, reliability audits, explicit verdicts, and plain-English explanations).
- **Extended statistics** (`experimentlens.extended`):
  - Two-arm **continuous metrics** (e.g. revenue per user, AOV, latency) using Welch's t-test, from summary stats or directly from a numeric CSV column.
  - **Multi-arm A/B/C+** binary tests with omnibus chi-square + Holm-Bonferroni, Bonferroni, or Benjamini-Hochberg correction.
  - Secondary **guardrail metric** regression checks (binary or continuous).
- **Raw CSV ingestion** (`experimentlens.ingestion`): user deduplication, timezone-aware UTC timestamp validation, optional auto-detected window, cross-group contamination checks, and SHA-256 dataset hashing.
- **Persistence & anti-peeking** (`experimentlens.storage`): thread-safe SQLite store saving analysis runs plus pre-generated canonical JSON/HTML reports so downloads never recalculate, with automatic `look_number` / `prior_looks` tracking.
- **Optional API-key authentication**: set `EXPERIMENTLENS_API_KEY` to protect `/api/v1/*` with `X-API-Key` (constant-time `hmac.compare_digest`). Leave blank for open local development or a public demo.

## API Endpoints

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/health` | Liveness check (`{"status": "ok"}`) |
| `GET` | `/ready` | Readiness check (`{"status": "ready"}`) |
| `GET` | `/version` | Package name and version |
| `GET` | `/metrics` | Process-local aggregate counters (no payloads stored) |
| `POST` | `/api/v1/ingestion/csv` | Validate & aggregate user-level CSV into arm counts (up to 10 MiB) |
| `POST` | `/api/v1/analyses` | Full 2-arm binary analysis, saved to SQLite with `run_id` & `look_number` |
| `POST` | `/api/v1/analyses/continuous` | Continuous metric Welch's t-test from summary stats |
| `POST` | `/api/v1/analyses/continuous/csv` | Continuous metric Welch's t-test directly from a CSV column |
| `POST` | `/api/v1/analyses/multi-arm` | Multi-arm A/B/C+ binary analysis with multiple-testing correction |
| `POST` | `/api/v1/analyses/guardrails` | Secondary guardrail regression checks |
| `GET` | `/api/v1/history` | List saved runs (`?limit=50&experiment_id=...`) |
| `GET` | `/api/v1/history/{run_id}` | Fetch one saved run |
| `DELETE` | `/api/v1/history/{run_id}` | Delete a saved run |
| `GET` | `/api/v1/reports/{run_id}/json` | Download stored canonical JSON report (no recomputation) |
| `GET` | `/api/v1/reports/{run_id}/html` | Download stored print-friendly HTML report (no recomputation) |
| `POST` | `/api/v1/reports/json` | Generate canonical JSON report from request payload |
| `POST` | `/api/v1/reports/html` | Generate print-friendly HTML report from request payload |

Interactive API docs are served at `/docs` (live: <https://nijamiq-api.onrender.com/docs>).

## Environment Variables

- `EXPERIMENTLENS_MAX_REQUEST_BYTES` (default `1048576`, range `1024`-`16777216`): JSON POST/PUT/PATCH body limit.
- `EXPERIMENTLENS_MAX_CSV_BYTES` (default `10485760`, range `1024`-`104857600`): CSV upload limit for `/api/v1/ingestion/csv`, `/api/v1/analyses/continuous/csv`, and `ingest_csv()`.
- `EXPERIMENTLENS_ALLOWED_HOSTS` (default `localhost,127.0.0.1,testserver`): comma-separated allowed Host headers.
- `EXPERIMENTLENS_CORS_ALLOWED_ORIGINS` (default empty): comma-separated HTTPS or loopback HTTP origins allowed by CORS.
- `EXPERIMENTLENS_DB_PATH` (default `data/experimentlens.db`; `/tmp/experimentlens.db` in Docker/Render): SQLite database file path.
- `EXPERIMENTLENS_API_KEY` (default empty): optional secret key required in `X-API-Key` header for `/api/v1/*`.

Security headers (`X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`, strict CSP, `Cache-Control: no-store`) are applied on every response. Request payloads, experiment IDs, and credentials are never logged.

## Run Locally & Validate

From the repository root:

```powershell
python -m pip install --constraint .\backend\constraints.txt -e ".\backend[test,lint,api]" build
$env:PYTHONPATH = "backend\src"
$env:EXPERIMENTLENS_CORS_ALLOWED_ORIGINS = "http://127.0.0.1:5173"
python -m uvicorn experimentlens.api:app --reload
```

Run tests and quality gates:

```powershell
$env:PYTHONPATH = "backend\src"
python -m pytest backend\tests -q
python -m ruff check backend\src backend\tests
python -m mypy --python-version 3.12 backend\src
```

Historical phase reports live in [`../docs/archive/reports/`](../docs/archive/reports/) (including `PHASE-7-RELEASE-READINESS.md`).
