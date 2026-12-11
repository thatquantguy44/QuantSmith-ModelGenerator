# RUNTIME — SOFR Volume-Median Influence and Clearing-Mix Sensitivity
Proposed module qmg.research.sofr_median_influence, not implemented. Config: cutoff_utc, source_ids, grain_version, cost_config, constraints, train_window, holdout_window, random_seed, fixture_mode. Input schema: business day × rate percentile: published SOFR quantiles/volume; optional eligible transaction rates/weights. After actual benchmark release; freeze vintage and model next release; no intraday assumption.
Future CLI examples (not runnable):
```bash
python -m qmg.research.sofr_median_influence.cli validate --config config.yaml
python -m qmg.research.sofr_median_influence.cli replay --synthetic --config config.yaml
python -m qmg.research.sofr_median_influence.cli evaluate --holdout --config config.yaml
```
Output contracts: manifest.json, baseline_metrics.json, candidate_metrics.json, evidence.md; gate Interval coverage at least 90% for nominal 90% bands and ≥10% lower interval score vs baseline; no claim of exact influence with aggregates.. Error states SOURCE_BLOCKED, FUTURE_DATA, INVALID_UNITS, INFEASIBLE, INSUFFICIENT_HOLDOUT. Fail closed; no live connectors or credentials.
