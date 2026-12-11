# Testing

No pass/fail counts are quoted here — totals move with on-disk runtime stores
and host environment. CI status is the source of truth (see the CI badge in
the root README).

## Commands (repository root, Python 3.11)

```bash
# Full suite
python -m pytest

# Per-competition suites (World Cup imports via the src. prefix; repo root cwd)
python -m pytest competitions/worldcup/tests
python -m pytest competitions/ucl/tests
python -m pytest competitions/laliga/tests
python -m pytest football_core/tests
python -m pytest tests

# Frontend unit tests
node --test web/static/refresh.test.mjs
```

## CI gates (`.github/workflows/ci.yml`)

1. `ruff check .`
2. `mypy football_core` (after installing mypy/types-requests/httpx)
3. Architecture gate: `pytest -v tests/test_quality_gates.py tests/test_layering_architecture.py tests/test_atomic_store_writes.py tests/test_hard02_swallow_sites.py`
4. Full suite with coverage: `pytest -rs --cov=football_core --cov-report=term-missing` — kernel floor `fail_under = 70` in `pyproject.toml` (football_core only)
5. `node --test web/static/refresh.test.mjs`

CI runs with `FOOTBALL_SNAPSHOT=1` on Python 3.11.

## What is covered

- **football_core** — Elo math, Poisson simulation, tiebreakers, evaluation metrics, ensemble blending, weight-fitting contract, signal behaviour, generic odds-provider layer.
- **World Cup** — group/knockout format logic (Annex C, third-place), state persistence, fetch/parse adapters, counterfactual overrides.
- **UCL** — Swiss tiebreaker chain, playoff round, R16 bracket rules, two-legged ties, Monte Carlo determinism, bootstrap CIs, calibration.
- **LaLiga** — table rules, simulation, odds ingestion, MarketOddsSignal / market_only regression, historical leakage.
- **Cross-cutting (`tests/`)** — canonical ensemble guarantees, layering architecture, atomic store writes, production integration.

## Fresh-checkout caveat

On a pristine clone, some integration tests fail with missing-file errors for
gitignored runtime stores (e.g. live-refresh outputs). Boot and simulation
work offline regardless. Produce stores via the UCL bootstrap or a live
refresh — see [GETTING-STARTED.md](GETTING-STARTED.md) and
[TROUBLESHOOTING.md](TROUBLESHOOTING.md). Browser E2E needs
`python -m playwright install chromium`.

## Conventions

Deterministic simulations: fixed seeds; tests assert exact or sum-to-one
invariants rather than timings. Provider tests exercise graceful degradation.
