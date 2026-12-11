# Documentation index

FOOTBALL is a multi-competition football prediction and Monte Carlo
simulation engine. This index is the canonical map of the internal
documentation. Start here, then follow the owner document for each topic —
do not duplicate their content elsewhere.

## Start here

| Reader | Read | Why |
|---|---|---|
| First-time user | [Getting started](GETTING-STARTED.md) | Install Python 3.11, run offline, verify with `/health` |
| Evaluator / researcher | [Research & evaluation](#research--evaluation) below | Methodology, negative results, and limitations |
| Developer | [Development](DEVELOPMENT.md) then [Architecture](ARCHITECTURE.md) | Commands, invariants, layer boundaries |
| Operator | [Deployment](../DEPLOYMENT.md) and [Configuration](CONFIGURATION.md) | Render/Cloudflare model, environment variables |
| API consumer | [API reference](API.md) | Confirmed routes only, grouped by competition |

## Canonical owners

| Topic | Authoritative document |
|---|---|
| Installation / first run | [GETTING-STARTED.md](GETTING-STARTED.md) |
| Environment variables & data modes | [CONFIGURATION.md](CONFIGURATION.md) |
| HTTP API | [API.md](API.md) |
| System design & layer boundaries | [ARCHITECTURE.md](ARCHITECTURE.md) |
| Web-layer freshness/refresh design | [../web/ARCHITECTURE.md](../web/ARCHITECTURE.md) (pointer to ARCHITECTURE.md) |
| Development workflow & conventions | [DEVELOPMENT.md](DEVELOPMENT.md) |
| Tests & CI gates | [TESTING.md](TESTING.md) |
| Deployment & rollback | [../DEPLOYMENT.md](../DEPLOYMENT.md) |
| Simulation truth audit | [SIMULATION-AUDIT.md](SIMULATION-AUDIT.md) |
| Provider behaviour truth-check | [PROVIDER-TRUTH-CHECK.md](PROVIDER-TRUTH-CHECK.md) |
| Fixture identity rules | [FIXTURE-IDENTITY.md](FIXTURE-IDENTITY.md) |
| Troubleshooting | [TROUBLESHOOTING.md](TROUBLESHOOTING.md) |
| Research/evaluation synthesis | [RESEARCH.md](RESEARCH.md) |
| Security reporting | [../SECURITY.md](../SECURITY.md) |
| Contributing | [../CONTRIBUTING.md](../CONTRIBUTING.md) |

## Research & evaluation

Evaluation numbers live only in the generated historical artifacts; this
index links to them and never copies their values as current claims:

- World Cup — [COVERAGE](../competitions/worldcup/data/historical/COVERAGE.md) ·
  [EVALUATION](../competitions/worldcup/data/historical/evaluation/EVALUATION.md)
- Champions League — [COVERAGE](../competitions/ucl/data/historical/COVERAGE.md) ·
  [EVALUATION](../competitions/ucl/data/historical/evaluation/EVALUATION.md) ·
  shadow evaluation under
  [competitions/ucl/data/shadow/2026_27/](../competitions/ucl/data/shadow/2026_27/SHADOW_EVALUATION.md)
- LaLiga — [COVERAGE](../competitions/laliga/data/historical/COVERAGE.md) ·
  [EVALUATION](../competitions/laliga/data/historical/evaluation/EVALUATION.md)

See [RESEARCH.md](RESEARCH.md) for the honest synthesis, including where the
market-only baseline wins and where no skill is declared.
