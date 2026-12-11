# RUNTIME — CCP Cash-Margin Remuneration Opportunity Cost
Proposed module qmg.research.ccp_cash_remuneration, not implemented. Config: cutoff_utc, source_ids, grain_version, cost_config, constraints, train_window, holdout_window, random_seed, fixture_mode. Input schema: member × margin account × day: balances, credited rates, value dates, eligible securities, haircuts, treasury rates. Before authorized daily collateral decision; only published terms and available balances; reconcile realized credits later.
Future CLI examples (not runnable):
```bash
python -m qmg.research.ccp_cash_remuneration.cli validate --config config.yaml
python -m qmg.research.ccp_cash_remuneration.cli replay --synthetic --config config.yaml
python -m qmg.research.ccp_cash_remuneration.cli evaluate --holdout --config config.yaml
```
Output contracts: manifest.json, baseline_metrics.json, candidate_metrics.json, evidence.md; gate Net carry, credit residual and coverage; ≥5% lower cost, zero coverage breaches.. Error states SOURCE_BLOCKED, FUTURE_DATA, INVALID_UNITS, INFEASIBLE, INSUFFICIENT_HOLDOUT. Fail closed; no live connectors or credentials.
