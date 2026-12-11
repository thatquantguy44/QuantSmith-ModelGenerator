# RUNTIME — Taiwan Semiconductor Electricity Tariff Pass-Through
Proposed module qmg.research.taiwan_chip_power_tariffs, not implemented. Config: cutoff_utc, source_ids, grain_version, cost_config, constraints, train_window, holdout_window, random_seed, fixture_mode. Input schema: issuer × quarter × tariff class: public tariff notices, power consumption/disclosures, revenue, capacity utilization, FX. After verified tariff announcement and relevant filing publication; treatment dates separate from implementation.
Future CLI examples (not runnable):
```bash
python -m qmg.research.taiwan_chip_power_tariffs.cli validate --config config.yaml
python -m qmg.research.taiwan_chip_power_tariffs.cli replay --synthetic --config config.yaml
python -m qmg.research.taiwan_chip_power_tariffs.cli evaluate --holdout --config config.yaml
```
Output contracts: manifest.json, baseline_metrics.json, candidate_metrics.json, evidence.md; gate Margin MAE, out-of-issuer error; ≥10% improvement and sign stability; no causal claim absent parallel trends.. Error states SOURCE_BLOCKED, FUTURE_DATA, INVALID_UNITS, INFEASIBLE, INSUFFICIENT_HOLDOUT. Fail closed; no live connectors or credentials.
