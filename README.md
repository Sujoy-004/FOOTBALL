# FOOTBALL

[![Live Application](https://img.shields.io/badge/Live%20Application-football.iamsujoy004.workers.dev-brightgreen?style=for-the-badge&logo=cloudflare)](https://football.iamsujoy004.workers.dev)
[![Python 3.11](https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/downloads/)
[![CI](https://img.shields.io/github/actions/workflow/status/Sujoy-004/FOOTBALL/ci.yml?branch=main&logo=github)](https://github.com/Sujoy-004/FOOTBALL/actions)
[![License MIT](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)

FOOTBALL simulates up to a million seeded futures of the World Cup, Champions League and LaLiga — while every result that has already happened stays an immutable, never-resampled fact.

Most prediction tools blend what happened with what might happen. FOOTBALL keeps them in separate rooms: played matches are facts, simulated matches are labelled forecasts, and when data is missing it says so. Underneath: a five-signal ensemble, a bivariate Poisson score model, and one generic Monte Carlo engine driving three competition brains.

![FOOTBALL launch film: a million simulated futures against immutable real results](assets/demo/football-brag.webp)

[Watch the launch film (WebM, 877 KB)](assets/demo/football-brag.webm) · [Live application](https://football.iamsujoy004.workers.dev) · [Edge mirror](https://football.pages.dev) · [Documentation](docs/README.md)

> Deployment hostnames are being reconciled — the Render API hostname in `web/static/config.js` and `DEPLOYMENT.md` currently differ. See [DEPLOYMENT.md](DEPLOYMENT.md) before relying on either. Live endpoints were not reverified during this documentation pass.

## What it does

- **Simulates tournaments truthfully.** Played matches are substituted verbatim in every iteration — never resampled. Only unresolved outcomes are sampled, and completed competitions answer `not_needed` instead of inventing probabilities.
- **Predicts matches with five signals** — `refined_elo`, `market_odds`, `rolling_form`, `squad_value`, `rest_days` — blended by one `EnsembleEngine`, with a bivariate Poisson score model driven by rating differences. Missing signals degrade honestly (for example to uniform thirds), never to fabricated values.
- **Runs seeded Monte Carlo on demand.** User-triggered, asynchronous, 1–1,000,000 runs (rejected, never clamped), each with provenance `{real_results_preserved, simulated_matches_only}` and live progress polling.
- **Runs fully offline.** Committed snapshots serve every dashboard with zero network calls; live keys are optional.


## Supported competitions

| Competition | Format | Dashboard |
|---|---|---|
| World Cup 2026 | 48 teams, 12 groups, Annex-C third-place routing, R32 to Final plus third-place playoff | `/worldcup` |
| UEFA Champions League 2026/27 | 36-team Swiss league (active default; 2025/26 selectable as history), playoff round, seeded R16 | `/ucl` |
| LaLiga EA Sports 2026/27 | 20-team double round-robin, top-4 Champions League / Europa / Conference / 18–20 relegation | `/laliga` |

Adding a competition means one brain plus one registry entry — no changes to `football_core`. See [Architecture](docs/ARCHITECTURE.md).

## Quickstart (offline, no keys)

Prerequisite: Python 3.11.x (`3.11.8` pinned in `.python-version`). From the repository root:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m web.server --offline
```

```bash
python3.11 -m venv .venv && source .venv/bin/activate
python -m pip install -r requirements.txt
python -m web.server --offline
```

Then open `http://127.0.0.1:8080` and verify:

```bash
curl http://127.0.0.1:8080/health
```

Expected: JSON with `"status": "ok"`, a `database` label (`fallback_json` without `DATABASE_URL`), and per-competition status. Full walkthrough: [Getting started](docs/GETTING-STARTED.md).

## How prediction and simulation work

```mermaid
flowchart LR
    A[Played results<br/>immutable facts] --> C[MonteCarloEngine]
    B[Five-signal ensemble<br/>+ bivariate Poisson] --> C
    C --> D[Simulated futures<br/>labelled SIMULATION]
    D --> E[Aggregated probabilities<br/>+ provenance]
```

- `football_core` owns the truth vocabulary (`MatchStatus`, `ResultProvenance`), signals, blending, Poisson model, and the generic engine. It imports nothing from competitions or web.
- Each brain in `competitions/` owns one format behind a `SimulationRules` adapter: one call simulates one full tournament.
- The web layer (`web/`) only discovers, mounts (`/worldcup`, `/ucl`, `/laliga`), and serves. Reads never acquire data; refresh is explicit. Details: [Architecture](docs/ARCHITECTURE.md) · [API](docs/API.md).

### Signals at a glance

| Signal | Source | Missing-data behaviour |
|---|---|---|
| `refined_elo` | Self-calculated Elo (seed + local replay) | 1500 baseline |
| `market_odds` | De-vigged bookmaker odds | Uniform thirds |
| `rolling_form` | Recent results | Neutral form |
| `squad_value` | Squad-value data | Median imputation |
| `rest_days` | Fixture gaps | Assumes 7 days |

Weights resolve explicit dict → committed `config/signal_weights.json` → uniform. Fitting is inverse log-loss only. No accuracy or ML skill claims are made — see [Research](docs/RESEARCH.md), including where the market-only baseline wins.

## Data modes and odds

- **Offline snapshot** (`--offline` / `FOOTBALL_SNAPSHOT=1`): zero network, committed data.
- **Explicit refresh** (`POST …/api/refresh`): per-competition ingestion from football-data.org. `python -m web.server` preloads at boot by default; `--no-preload` and uvicorn boot lazily. A plain `GET` never fetches.
- **Honest emptiness**: a provider answering with zero matches for a future season reports `deferred/provider-empty`, not stale — committed fixtures keep serving.
- **Bookmaker odds** (optional, The Odds API): LaLiga is wired end-to-end; UCL keeps its existing path; the World Cup is odds-free. Odds are de-vigged and freshness-checked pre-kickoff; missing/invalid/stale odds stay labelled `MISSING`/`INVALID`/`STALE` — never fabricated. Full detail: [Configuration](docs/CONFIGURATION.md).

## Performance (dated measurement)

Measured on a mid-range laptop, single-threaded, engine time unless noted (treat as historical, not a promise):

| Competition | Runs | Wall time |
|---|---:|---|
| World Cup | 10,000 | ~5.7 s |
| World Cup | 1,000,000 | ~682 s (~11 min) |
| UCL | 5,000 (default) | ~9.3 s engine / ~12 s served |

UCL top-5 membership was identical between 5,000 and 10,000 runs at fixed seed (max champion-probability delta 0.0047) — a sampling-stability observation, not a convergence proof.

## Testing and evaluation honesty

- Tests: `python -m pytest` and `node --test web/static/refresh.test.mjs`. No pass counts are asserted here; CI is the source of truth. See [Testing](docs/TESTING.md).
- Evaluation: Brier/log-loss/ECE/RPS metrics exist, and historical evaluations are preserved with their caveats — including market-only beating the ensemble on UCL holdout, LaLiga's 4-signal historical renormalisation, the World Cup verdict **not declared**, and the UCL 2026/27 shadow run at `insufficient_evidence (n=0)`. Synthesis: [Research](docs/RESEARCH.md). **No validated skill claims.**

## Known limitations

- WC knockout probabilities use matchup-aware Elo rather than the full ensemble (bracket slots have no team identity until resolved).
- Mid-tournament WC bracket occupants come from a deterministic projection, not per-node labels.
- Simulations cannot be cancelled; polling is one-shot after a terminal state.
- UCL Elo falls back wholesale to UEFA-coefficient ratings when the seed cannot resolve every fixture team — never a partial mix.
- Labeled history is still accumulating; see [Research](docs/RESEARCH.md).

## Documentation map

| Need | Document |
|---|---|
| Run it | [Getting started](docs/GETTING-STARTED.md) · [Troubleshooting](docs/TROUBLESHOOTING.md) |
| Configure it | [Configuration](docs/CONFIGURATION.md) |
| Use the API | [API reference](docs/API.md) |
| Understand the design | [Architecture](docs/ARCHITECTURE.md) · [Web layer](web/ARCHITECTURE.md) |
| Develop / test | [Development](docs/DEVELOPMENT.md) · [Testing](docs/TESTING.md) |
| Deploy / operate | [Deployment](DEPLOYMENT.md) · [Security](SECURITY.md) |
| Evaluate claims | [Research](docs/RESEARCH.md) · [Simulation audit](docs/SIMULATION-AUDIT.md) |
| Full index | [docs/README.md](docs/README.md) |

## Contributing and security

See [CONTRIBUTING.md](CONTRIBUTING.md). Report vulnerabilities privately per [SECURITY.md](SECURITY.md) — please do not open public issues for security reports.

## License and attribution

Original source code is released under the [MIT License](LICENSE) © 2026 Sujoy. The MIT license covers the prediction algorithms, simulation engines, orchestration, and web application. It does not grant rights to:

- **Bundled fonts** (`web/static/fonts/`): Space Grotesk, Manrope, and JetBrains Mono under the [SIL Open Font License 1.1](web/static/fonts/OFL.txt).
- **Sports data** (`competitions/*/data/`): compiled from public-domain sources, research archives (football-data.co.uk academic terms), and mirrors under their own licences — see each `COVERAGE.md`.
- **External API data**: fixture, score, and odds data governed by the football-data.org and The Odds API terms.
- **Trademarks**: FIFA World Cup, UEFA Champions League, LaLiga, club names and badges belong to their holders. Unofficial and unaffiliated with FIFA, UEFA, or LNFP.
