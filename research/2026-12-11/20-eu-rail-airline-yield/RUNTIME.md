# RUNTIME — EU Rail Entry and Airline Route Yield Substitution
Proposed module qmg.research.eu_rail_airline_yield, not implemented. Config: cutoff_utc, source_ids, grain_version, cost_config, constraints, train_window, holdout_window, random_seed, fixture_mode. Input schema: corridor × month: actual service entry, journey time, passenger counts, historical fares/capacity, fuel, operator exposures. At confirmed public entry or timetable publication for prospective forecasting; use as-known dates and releases.
Future CLI examples (not runnable):
```bash
python -m qmg.research.eu_rail_airline_yield.cli validate --config config.yaml
python -m qmg.research.eu_rail_airline_yield.cli replay --synthetic --config config.yaml
python -m qmg.research.eu_rail_airline_yield.cli evaluate --holdout --config config.yaml
```
Output contracts: manifest.json, baseline_metrics.json, candidate_metrics.json, evidence.md; gate Yield MAE, pretrend/placebo checks, ≥10% MAE improvement; no causal claim if identification fails.. Error states SOURCE_BLOCKED, FUTURE_DATA, INVALID_UNITS, INFEASIBLE, INSUFFICIENT_HOLDOUT. Fail closed; no live connectors or credentials.
