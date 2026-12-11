# RUNTIME — Rule 201 Trigger and Stock-Loan Demand Elasticity
Proposed module qmg.research.rule201_borrow_elasticity, not implemented. Config: cutoff_utc, source_ids, grain_version, cost_config, constraints, train_window, holdout_window, random_seed, fixture_mode. Input schema: security × timestamp: official restriction activation, quote/trade history, locates, security master incl delistings. At verified trigger timestamp or next open; never use final intraday low to decide earlier.
Future CLI examples (not runnable):
```bash
python -m qmg.research.rule201_borrow_elasticity.cli validate --config config.yaml
python -m qmg.research.rule201_borrow_elasticity.cli replay --synthetic --config config.yaml
python -m qmg.research.rule201_borrow_elasticity.cli evaluate --holdout --config config.yaml
```
Output contracts: manifest.json, baseline_metrics.json, candidate_metrics.json, evidence.md; gate Count deviance, fill noninferiority; ≥10% lower deviance, density/balance and placebo checks; otherwise predictive only.. Error states SOURCE_BLOCKED, FUTURE_DATA, INVALID_UNITS, INFEASIBLE, INSUFFICIENT_HOLDOUT. Fail closed; no live connectors or credentials.
