# Getting started

The shortest verified path runs fully offline on committed snapshots — no
API keys, no network. Live refresh is optional.

## 1. Prerequisites

- Python **3.11.x** (repository pin: `3.11.8` in `.python-version`; CI uses 3.11)
- Git

## 2. Install (repository root)

Windows (PowerShell):

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Linux/macOS:

```bash
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Optional live-data keys: copy `.env.example` to `.env` and fill in
`FOOTBALL_DATA_ORG_KEY` (football-data.org fixtures/results) and/or
`THE_ODDS_API_KEY` (The Odds API bookmaker odds, LaLiga only wired — see
[CONFIGURATION.md](CONFIGURATION.md)). Never commit `.env`.

## 3. Run offline and verify

```bash
python -m web.server --offline
```

Expected: the server listens on `http://127.0.0.1:8080` and makes zero
network calls. Verify in a second terminal:

```bash
curl http://127.0.0.1:8080/health
```

Expected JSON includes `"status": "ok"`, a `database` label
(`fallback_json` when `DATABASE_URL` is unset), and per-competition
status. Unhealthy stores return HTTP 503 with `"status": "unhealthy"`.

Dashboards: `/` landing, `/worldcup`, `/ucl`, `/laliga`.
Without `--offline`, `python -m web.server` preloads fresh data at boot
(eager; see [CONFIGURATION.md](CONFIGURATION.md) "Data acquisition modes");
add `--no-preload` for lazy boot from stored data.

## 4. First simulation

```bash
curl -s -X POST http://127.0.0.1:8080/laliga/api/simulate -H 'Content-Type: application/json' -d '{"n_simulations": 5000, "seed": 42}'
curl -s http://127.0.0.1:8080/laliga/api/simulation/progress/<task_id>
```

Seeds make runs reproducible; counts must be 1–1,000,000. See [API.md](API.md).

## 5. Fresh-checkout bootstrap (UCL history)

```bash
python -m competitions.ucl.backfill          # knockout_results.json
python -m competitions.ucl.backfill --league # results.json
```

The UCL 2026/27 season needs no bootstrap: the tracked draw self-materializes
at server boot when no season pointer exists.

## 6. What-if and calibration

What-if is structured only (match + Elo delta; see API.md). Calibration
(`POST /worldcup/api/calibrate`, `POST /ucl/api/calibrate`) fits ensemble
weights by inverse log-loss and refuses below sample thresholds; until then
the uniform fallback applies.

## 7. Benchmark

```bash
python -m competitions.worldcup.benchmarks.benchmark_simulation
```

## Tests

`python -m pytest` runs the full suite. On a pristine clone, a minority of
integration tests fail with missing-file errors for gitignored runtime
stores (produced by a live refresh or bootstrap above) while boot and
simulation still work offline. See [TESTING.md](TESTING.md) and
[TROUBLESHOOTING.md](TROUBLESHOOTING.md).
