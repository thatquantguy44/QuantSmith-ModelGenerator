# RUNTIME — New Zealand Dairy Auction Product-Mix and NZD Risk
Proposed module qmg.research.nz_dairy_product_mix, not implemented. Config: cutoff_utc, source_ids, grain_version, cost_config, constraints, train_window, holdout_window, random_seed, fixture_mode. Input schema: auction event × product × delivery period: product price, supply/volume, timestamp, historical basket, FX. At published event results, next executable market session; weights pre-event and never contemporaneous sold mix.
Future CLI examples (not runnable):
```bash
python -m qmg.research.nz_dairy_product_mix.cli validate --config config.yaml
python -m qmg.research.nz_dairy_product_mix.cli replay --synthetic --config config.yaml
python -m qmg.research.nz_dairy_product_mix.cli evaluate --holdout --config config.yaml
```
Output contracts: manifest.json, baseline_metrics.json, candidate_metrics.json, evidence.md; gate NZD volatility/revenue forecast MAE, net hedge cost; ≥10% improvement across held-out events.. Error states SOURCE_BLOCKED, FUTURE_DATA, INVALID_UNITS, INFEASIBLE, INSUFFICIENT_HOLDOUT. Fail closed; no live connectors or credentials.
