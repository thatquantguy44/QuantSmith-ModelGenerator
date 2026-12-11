# RUNTIME — Poland EU Recovery Disbursement to Construction Backlog
Proposed module qmg.research.poland_eu_payment_backlog, not implemented. Config: cutoff_utc, source_ids, grain_version, cost_config, constraints, train_window, holdout_window, random_seed, fixture_mode. Input schema: project/milestone × dated decision × issuer: payment request, authorization, actual disbursement, award, backlog, EUR/PLN. At publication of official decision; do not treat approval as cash receipt.
Future CLI examples (not runnable):
```bash
python -m qmg.research.poland_eu_payment_backlog.cli validate --config config.yaml
python -m qmg.research.poland_eu_payment_backlog.cli replay --synthetic --config config.yaml
python -m qmg.research.poland_eu_payment_backlog.cli evaluate --holdout --config config.yaml
```
Output contracts: manifest.json, baseline_metrics.json, candidate_metrics.json, evidence.md; gate Backlog MAE, evidence-state precision ≥98%; ≥10% MAE improvement across issuer holdouts.. Error states SOURCE_BLOCKED, FUTURE_DATA, INVALID_UNITS, INFEASIBLE, INSUFFICIENT_HOLDOUT. Fail closed; no live connectors or credentials.
