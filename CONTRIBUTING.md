# Contributing

Thanks for your interest. This is a single-maintainer MIT project; keep
changes small, evidence-based, and docs-with-code.

## Before you start

- Read [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md) (setup, layering invariants, branch conventions) and [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).
- Run local gates: `ruff check .`, `mypy football_core`, `python -m pytest`, `node --test web/static/refresh.test.mjs` (see [docs/TESTING.md](docs/TESTING.md)).
- Branch from `main`: `feat/<name>`, `fix/<description>`, or `wip/<topic>`; target PRs at `main`.

## Rules that protect the project

- Never commit `.env`, API keys, or secrets. Keys stay server-side; logs/errors are redacted by design (see [SECURITY.md](SECURITY.md)).
- Played matches are immutable facts; simulated output must stay labelled and quarantined. Missing data degrades honestly — never fabricate values.
- Do not edit evaluation numbers in historical artifacts; link to them.
- Preserve third-party terms: bundled fonts are SIL OFL 1.1 (`web/static/fonts/OFL.txt`); sports data and API data remain under their providers' terms; competition/club marks belong to their holders — this project is unofficial and unaffiliated with FIFA, UEFA, or LNFP.

## Reporting bugs

Include reproduction steps, OS/Python version (3.11.x), and whether you ran
offline. Security issues: follow [SECURITY.md](SECURITY.md) — do not open a public issue.
