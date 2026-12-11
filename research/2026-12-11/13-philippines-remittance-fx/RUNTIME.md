# RUNTIME — Philippines Remittance Origin Mix and PHP Risk
Proposed module qmg.research.philippines_remittance_fx, not implemented. Config: cutoff_utc, source_ids, grain_version, cost_config, constraints, train_window, holdout_window, random_seed, fixture_mode. Input schema: country/source × reference month: BSP USD remittances, published time, source exchange rates, local FX. At observed public monthly release, forecast following 30 days; not the reference month.
Future CLI examples (not runnable):
```bash
python -m qmg.research.philippines_remittance_fx.cli validate --config config.yaml
python -m qmg.research.philippines_remittance_fx.cli replay --synthetic --config config.yaml
python -m qmg.research.philippines_remittance_fx.cli evaluate --holdout --config config.yaml
```
Output contracts: manifest.json, baseline_metrics.json, candidate_metrics.json, evidence.md; gate Volatility MAE, calibration and FX hedge RMSE; ≥10% error reduction and stable sign on held-out regimes.. Error states SOURCE_BLOCKED, FUTURE_DATA, INVALID_UNITS, INFEASIBLE, INSUFFICIENT_HOLDOUT. Fail closed; no live connectors or credentials.
