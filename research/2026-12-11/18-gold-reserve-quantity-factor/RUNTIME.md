# RUNTIME — Official Gold Reserve Quantity versus Valuation Factor
Proposed module qmg.research.gold_reserve_quantity_factor, not implemented. Config: cutoff_utc, source_ids, grain_version, cost_config, constraints, train_window, holdout_window, random_seed, fixture_mode. Input schema: country × reserve reporting period: gold quantity/value, publication date, gold spot, real rates, coverage. After each country's actual release; asynchronous countries not backfilled before publication.
Future CLI examples (not runnable):
```bash
python -m qmg.research.gold_reserve_quantity_factor.cli validate --config config.yaml
python -m qmg.research.gold_reserve_quantity_factor.cli replay --synthetic --config config.yaml
python -m qmg.research.gold_reserve_quantity_factor.cli evaluate --holdout --config config.yaml
```
Output contracts: manifest.json, baseline_metrics.json, candidate_metrics.json, evidence.md; gate Out-of-sample RMSE, calibration, net-cost simulation; ≥5% RMSE improvement; publication-delay placebo.. Error states SOURCE_BLOCKED, FUTURE_DATA, INVALID_UNITS, INFEASIBLE, INSUFFICIENT_HOLDOUT. Fail closed; no live connectors or credentials.
