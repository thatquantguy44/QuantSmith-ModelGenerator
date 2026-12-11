# RUNTIME — Repo Haircut–Rate Joint Quote Frontier
Proposed module qmg.research.repo_haircut_rate_frontier, not implemented. Config: cutoff_utc, source_ids, grain_version, cost_config, constraints, train_window, holdout_window, random_seed, fixture_mode. Input schema: RFQ × simultaneous quote pair: cash, collateral value, haircut convention, executable rate, term, fees, risk terms. Before quote expiry; only alternatives executable at identical decision time.
Future CLI examples (not runnable):
```bash
python -m qmg.research.repo_haircut_rate_frontier.cli validate --config config.yaml
python -m qmg.research.repo_haircut_rate_frontier.cli replay --synthetic --config config.yaml
python -m qmg.research.repo_haircut_rate_frontier.cli evaluate --holdout --config config.yaml
```
Output contracts: manifest.json, baseline_metrics.json, candidate_metrics.json, evidence.md; gate Net cost per cash dollar, quote coverage; ≥5% improvement, no higher approved risk or legal violations.. Error states SOURCE_BLOCKED, FUTURE_DATA, INVALID_UNITS, INFEASIBLE, INSUFFICIENT_HOLDOUT. Fail closed; no live connectors or credentials.
