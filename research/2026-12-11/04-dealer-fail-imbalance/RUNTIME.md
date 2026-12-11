# RUNTIME — Primary-Dealer Receive/Deliver Fail Imbalance Monitor
Proposed module qmg.research.dealer_fail_imbalance, not implemented. Config: cutoff_utc, source_ids, grain_version, cost_config, constraints, train_window, holdout_window, random_seed, fixture_mode. Input schema: week × asset category: cumulative receive/deliver fails, financing volume, release date and revisions. First public release after reporting week; forecast next not-yet-published week.
Future CLI examples (not runnable):
```bash
python -m qmg.research.dealer_fail_imbalance.cli validate --config config.yaml
python -m qmg.research.dealer_fail_imbalance.cli replay --synthetic --config config.yaml
python -m qmg.research.dealer_fail_imbalance.cli evaluate --holdout --config config.yaml
```
Output contracts: manifest.json, baseline_metrics.json, candidate_metrics.json, evidence.md; gate Pinball loss, alert precision; ≥10% improvement at same false alert rate.. Error states SOURCE_BLOCKED, FUTURE_DATA, INVALID_UNITS, INFEASIBLE, INSUFFICIENT_HOLDOUT. Fail closed; no live connectors or credentials.
