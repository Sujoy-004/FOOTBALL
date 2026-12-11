# API reference

Canonical catalogue of the HTTP routes registered in code
(`web/server.py`, `web/wc_app.py`, `web/ucl_app.py`, `web/laliga_app.py`,
`web/health.py`). Only confirmed routes are listed. Response schemas are
competition-owned payloads; this document records method, purpose, auth, and
the stable simulation contracts — inspect the live JSON for field-level detail.

Conventions:

- Each competition is mounted at its prefix: `/worldcup`, `/ucl`,
  `/laliga`. Paths below are relative to that prefix unless marked root.
- Reads are pure: a `GET` never triggers provider acquisition. Ingestion
  happens only via `POST …/api/refresh`, the eager preload
  (`FOOTBALL_PRELOAD_ALL=1`, the `python -m web.server` default), or tests.
- Manual refresh is blocked in production without `ADMIN_KEY`
  (`X-Admin-Key` header or `?admin_key=`); see [SECURITY.md](../SECURITY.md).
- Simulation is asynchronous: start with `POST …/api/simulate`, poll
  `GET …/api/simulation/progress/{task_id}` (or `GET …/api/simulation`).
  Run counts must be integers 1–1,000,000 and are rejected, never clamped.

## Root

| Method & path | Purpose | Auth |
|---|---|---|
| `GET /health` | In-memory readiness/keep-awake probe: status, uptime, database label, per-competition status | none |
| `GET /`, `GET /poster`, `GET /cockpit` | Landing / SPA shell | none |
| `POST /api/admin/sync` | Operator: run sync for all competitions | `X-Admin-Key` (required in production; see SECURITY.md) |

## Shared per-competition routes

Available under each of `/worldcup`, `/ucl`, `/laliga` unless noted:

| Method & path | Purpose |
|---|---|
| `GET /api/data` | Factual data payload for the dashboard |
| `GET /api/boot` | Boot/derived holder snapshot state |
| `GET /api/simulation` | Current simulation state/support |
| `GET /api/standings` | Standings/table |
| `GET /api/signals` | Signal roster and weights/coverage |
| `GET /api/elo` | Elo ratings used by the ensemble |
| `GET /api/blend` | Blended match probabilities |
| `POST /api/simulate` | Start a seeded Monte Carlo run (`{n_simulations, seed?}`) |
| `GET /api/simulation/progress/{task_id}` | Poll an async run; `not_found` for unknown ids |
| `GET /api/validation` | Validation/evaluation summary |
| `GET /api/report` | Generated report payload |
| `GET /api/match/insight` | Match intelligence (form, head-to-head, distribution) |
| `POST /api/what-if` | Structured what-if (Elo delta → baseline vs adjusted) |
| `POST /api/refresh` | Explicit re-ingestion for this competition only (production: admin key) |

## Competition-specific routes

### World Cup (`/worldcup`)

| Method & path | Purpose |
|---|---|
| `GET /api/overview` | Overview aggregate |
| `GET /api/bracket`, `GET /api/bracket/full`, `GET /api/bracket/data` | Bracket views |
| `GET /api/evaluation` | Evaluation payload |
| `GET /api/signal/{name}` | Single signal detail |
| `POST /api/simulate-from-match` | Simulate starting from a chosen match |
| `POST /api/match/what-if` | Match-scoped what-if |
| `POST /api/calibrate` | Fit ensemble weights by inverse log-loss (refuses below sample threshold) |

### UCL (`/ucl`)

| Method & path | Purpose |
|---|---|
| `GET /api/seasons` | List available seasons |
| `POST /api/season` | Select the active season |
| `GET /api/odds` | Odds status/coverage |
| `POST /api/reset` | Reset simulation/state for the active season |
| `POST /api/calibrate` | Fit ensemble weights from the active season ledger (gitignored runtime output) |

### LaLiga (`/laliga`)

| Method & path | Purpose |
|---|---|
| `GET /api/seasons` | List available seasons |
| `POST /api/season` | Select the active season |
| `GET /api/fixtures` | Fixture list |
| `GET /api/odds` | Odds status/coverage (only competition with The Odds API wired end-to-end) |
| `GET /api/state` | Competition state |
| `POST /api/reset` | Reset simulation/state |

## Simulation contracts

- Statuses: `not_requested`, `running`, `completed`, `not_needed`,
  `unavailable`, `failed`, `validation_error` (plus `not_found` on poll).
- Completed-run metadata includes `{requested, status, requested_count,
  count, seed, provenance}` where provenance asserts
  `real_results_preserved: true` and `simulated_matches_only: true`.
- Played matches are substituted verbatim and never resampled; a completed
  competition answers `not_needed` rather than fabricating probabilities.

## Examples

```bash
# Start a reproducible run, then poll it (from the repository root)
curl -s -X POST http://127.0.0.1:8080/laliga/api/simulate \
  -H 'Content-Type: application/json' \
  -d '{"n_simulations": 5000, "seed": 42}'
curl -s http://127.0.0.1:8080/laliga/api/simulation/progress/<task_id>
```

```bash
# Operator sync (production requires X-Admin-Key; never commit a real key)
curl -s -X POST http://127.0.0.1:8080/api/admin/sync -H 'X-Admin-Key: <ADMIN_KEY>'
```

See [CONFIGURATION.md](CONFIGURATION.md) for data modes and
[ARCHITECTURE.md](ARCHITECTURE.md) for the simulation engine behind these routes.
