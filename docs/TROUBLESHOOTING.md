# Troubleshooting

Grounded entries only — symptom, cause, diagnosis, resolution.

## Server will not start / wrong Python

- **Symptom:** install or import errors on Python 3.10/3.12+.
- **Cause:** the supported runtime is Python 3.11.x (`.python-version` = 3.11.8; CI 3.11).
- **Resolution:** use Python 3.11, recreate the venv, reinstall `requirements.txt`. See [GETTING-STARTED.md](GETTING-STARTED.md).

## Dashboard shows stored/stale data, no live data

- **Symptom:** UI reports fallback/stale or old snapshots.
- **Cause:** no provider key configured, a failed refresh, or explicit offline mode (`--offline` / `FOOTBALL_SNAPSHOT=1`).
- **Diagnosis:** `GET /health`; check `POST …/api/refresh` result.
- **Resolution:** set `FOOTBALL_DATA_ORG_KEY` in `.env` (see [CONFIGURATION.md](CONFIGURATION.md)), or accept offline snapshots. Reads never acquire — a plain `GET` will not refresh.

## UCL 2026/27 refresh reports `deferred (provider-empty)`

- **Expected, not a failure:** football-data.org returned HTTP 200 with zero
  finished matches for the future season. Committed draw-derived fixtures keep
  serving until live results are published. Distinct from stale/failure.

## Tests fail on a pristine clone with missing files

- **Symptom:** `FileNotFoundError` for `results.json` / `played.json` etc.
- **Cause:** runtime stores are gitignored; only seed data is committed.
- **Resolution:** run the UCL bootstrap in [GETTING-STARTED.md](GETTING-STARTED.md) §5, or a live refresh; boot/simulation work offline regardless. See [TESTING.md](TESTING.md).

## Browser E2E tests cannot find Chromium

- **Symptom:** Playwright tests error at browser launch.
- **Resolution:** `python -m playwright install chromium` (requires the pinned test dependencies from `requirements.txt`).

## Local UI calls a production API unexpectedly

- **Symptom:** local dashboard talks to a remote Render host.
- **Cause:** `web/static/config.js` ships a production `API_URL` by default.
- **Resolution:** that file is application code (not edited by documentation work); for local same-origin serving set `API_URL: ""` locally without committing secrets. Maintainer confirmation of the canonical production hostname is outstanding — see [../DEPLOYMENT.md](../DEPLOYMENT.md).

## Port already in use

- **Resolution:** `python -m web.server --offline --port 8081`, or set `PORT`.
