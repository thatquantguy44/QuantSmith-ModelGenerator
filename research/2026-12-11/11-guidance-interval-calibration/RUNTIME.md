# RUNTIME — US Earnings Guidance Interval Calibration
Proposed module qmg.research.guidance_interval_calibration, not implemented. Config: cutoff_utc, source_ids, grain_version, cost_config, constraints, train_window, holdout_window, random_seed, fixture_mode. Input schema: issuer × metric × filing accession: guidance range, basis, fiscal period, release time, subsequent first reported outcome. After first verified public guidance; corrections become new events; outcome never input.
Future CLI examples (not runnable):
```bash
python -m qmg.research.guidance_interval_calibration.cli validate --config config.yaml
python -m qmg.research.guidance_interval_calibration.cli replay --synthetic --config config.yaml
python -m qmg.research.guidance_interval_calibration.cli evaluate --holdout --config config.yaml
```
Output contracts: manifest.json, baseline_metrics.json, candidate_metrics.json, evidence.md; gate Interval score, empirical coverage, extraction precision ≥98%; ≥10% score improvement at ≥70% eligible coverage.. Error states SOURCE_BLOCKED, FUTURE_DATA, INVALID_UNITS, INFEASIBLE, INSUFFICIENT_HOLDOUT. Fail closed; no live connectors or credentials.
