# RUNTIME — US Corporate Bond Covenant Amendment Risk
Proposed module qmg.research.bond_covenant_amendment_risk, not implemented. Config: cutoff_utc, source_ids, grain_version, cost_config, constraints, train_window, holdout_window, random_seed, fixture_mode. Input schema: issuer × issue × indenture version: executed/amended documents, filing timestamps, approved clause taxonomy, credit events. At filed amendment timestamp and independently approved mapping; future agreement or outcome excluded.
Future CLI examples (not runnable):
```bash
python -m qmg.research.bond_covenant_amendment_risk.cli validate --config config.yaml
python -m qmg.research.bond_covenant_amendment_risk.cli replay --synthetic --config config.yaml
python -m qmg.research.bond_covenant_amendment_risk.cli evaluate --holdout --config config.yaml
```
Output contracts: manifest.json, baseline_metrics.json, candidate_metrics.json, evidence.md; gate Brier, calibration, ≥98% clause evidence precision; ≥10% Brier gain and no unsupported clause classification.. Error states SOURCE_BLOCKED, FUTURE_DATA, INVALID_UNITS, INFEASIBLE, INSUFFICIENT_HOLDOUT. Fail closed; no live connectors or credentials.
