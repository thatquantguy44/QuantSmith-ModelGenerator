# RUNTIME — B14 — China RMB Fixing Surprise and Offshore Hedge Basis
Proposed only; commands do not exist.
```bash
python -m qmg.research.cnh_cny_fixing_surprise.cli validate --config config.yaml
python -m qmg.research.cnh_cny_fixing_surprise.cli replay --synthetic --config config.yaml
python -m qmg.research.cnh_cny_fixing_surprise.cli evaluate --holdout --config config.yaml
```
Config: run_id, as_of_utc, source_ids, source_license, immutable vintage, decision_clock, train/holdout, costs, capacity_limits, seed, output_dir; domain schema official central parity, prior CNY close, basket currencies, CNH/CNY quotes, forward points, holidays. Specific clock: Expectation frozen before fixing; trading decision only after actual publication and executable offshore quote; align local clocks.
Outputs: run_manifest.json, source_ledger.json, matched_baseline.json, candidate_metrics.json (hedge RMSE, cost-adjusted tracking error, tail loss), gate_result.json, reviewer.md. Fail closed with FUTURE_DATA, RIGHTS_BLOCKED, INFEASIBLE, MISSING_COST or INSUFFICIENT_SAMPLE. Fixture holiday mismatch, inverted quote sign, revised expectation. No actual runtime or data supplied.
