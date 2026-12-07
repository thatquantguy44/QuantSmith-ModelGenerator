# RUNTIME — B18 — South African PGM Powertrain-Mix Demand and Relative Margin
Proposed only; commands do not exist.
```bash
python -m qmg.research.pgm_powertrain_substitution.cli validate --config config.yaml
python -m qmg.research.pgm_powertrain_substitution.cli replay --synthetic --config config.yaml
python -m qmg.research.pgm_powertrain_substitution.cli evaluate --holdout --config config.yaml
```
Config: run_id, as_of_utc, source_ids, source_license, immutable vintage, decision_clock, train/holdout, costs, capacity_limits, seed, output_dir; domain schema IEA sales by powertrain, USGS supply, loadings ranges, producer volumes/cost, prices and FX. Specific clock: Use only observed historical EV data released at t; projections explicit scenario, never actual; annual report release vintages.
Outputs: run_manifest.json, source_ledger.json, matched_baseline.json, candidate_metrics.json (margin MAE, demand interval coverage, sensitivity), gate_result.json, reviewer.md. Fail closed with FUTURE_DATA, RIGHTS_BLOCKED, INFEASIBLE, MISSING_COST or INSUFFICIENT_SAMPLE. Fixture EV projection misclassified as realized; zero tailpipe catalyst for BEV but other uses separate. No actual runtime or data supplied.
