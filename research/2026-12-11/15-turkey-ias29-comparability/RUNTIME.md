# RUNTIME — Turkey IAS 29 Monetary Gain/Loss Comparability
Proposed module qmg.research.turkey_ias29_comparability, not implemented. Config: cutoff_utc, source_ids, grain_version, cost_config, constraints, train_window, holdout_window, random_seed, fixture_mode. Input schema: issuer × fiscal period × filing version: inflation indices, restated line items, monetary result, cash flow, functional currency. After official filing and index release; prior vintages remain unchanged.
Future CLI examples (not runnable):
```bash
python -m qmg.research.turkey_ias29_comparability.cli validate --config config.yaml
python -m qmg.research.turkey_ias29_comparability.cli replay --synthetic --config config.yaml
python -m qmg.research.turkey_ias29_comparability.cli evaluate --holdout --config config.yaml
```
Output contracts: manifest.json, baseline_metrics.json, candidate_metrics.json, evidence.md; gate Reconciliation residual and cash-flow MAE; ≥98% extraction precision, ≥10% MAE improvement at ≥60% coverage.. Error states SOURCE_BLOCKED, FUTURE_DATA, INVALID_UNITS, INFEASIBLE, INSUFFICIENT_HOLDOUT. Fail closed; no live connectors or credentials.
