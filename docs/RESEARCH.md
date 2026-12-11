# Research & evaluation

Synthesis only — numbers live in the linked historical artifacts and are
never edited here. **No validated skill claim is made for the live engine.**

## Sources

- World Cup: [COVERAGE](../competitions/worldcup/data/historical/COVERAGE.md) · [EVALUATION](../competitions/worldcup/data/historical/evaluation/EVALUATION.md)
- UCL: [COVERAGE](../competitions/ucl/data/historical/COVERAGE.md) · [EVALUATION](../competitions/ucl/data/historical/evaluation/EVALUATION.md) · [shadow 2026/27](../competitions/ucl/data/shadow/2026_27/SHADOW_EVALUATION.md)
- LaLiga: [COVERAGE](../competitions/laliga/data/historical/COVERAGE.md) · [EVALUATION](../competitions/laliga/data/historical/evaluation/EVALUATION.md)

## Honest findings (preserve these caveats)

- **LaLiga** holdout (train ≤ 2020-12-31) beats uniform, but market-only is
  stronger in most seasons; the historical run uses a **4-signal
  renormalisation** (no historical `squad_value`), not the live 5-signal engine.
- **UCL** holdout: ensemble loses to market-only by 0.0467 log-loss
  [0.0273, 0.0660]. Two-legged ties are scored per leg as 3-way H/D/A.
- **World Cup** verdict: **not declared** (holdout CI vs uniform crosses zero;
  no date-indexed national Elo feed, so `refined_elo` is unavailable rather
  than fabricated). The World Cup config uses the `elo` weight key, mapped to
  `refined_elo` by the evaluation harness (see its EVALUATION.md declaration).
- **UCL 2026/27 shadow** evaluation: `insufficient_evidence (n=0)` — no scored
  predictions yet; do not present it as evidence of skill.

Metrics (Brier, log-loss, ECE, RPS/TRPS) exist in `football_core/evaluation.py`;
an intrinsic metric is not proof of real-world effectiveness. Provenance and
licensing of historical corpora are recorded in each COVERAGE.md.
