# RUNTIME — A02 — Treasury Futures Margin Shock to Repo Demand
Proposed only; commands do not exist.
```bash
python -m qmg.research.futures_margin_repo_demand.cli validate --config config.yaml
python -m qmg.research.futures_margin_repo_demand.cli replay --synthetic --config config.yaml
python -m qmg.research.futures_margin_repo_demand.cli evaluate --holdout --config config.yaml
```
Config: run_id, as_of_utc, source_ids, source_license, immutable vintage, decision_clock, train/holdout, costs, capacity_limits, seed, output_dir; domain schema contract, signed category position, futures settlement price, multiplier, rate/volume vintage, issuance controls. Specific clock: Weekly COT after actual Friday publication; settlement and OFR releases after their published timestamps; forecast next five sessions.
Outputs: run_manifest.json, source_ledger.json, matched_baseline.json, candidate_metrics.json (pinball loss, exceedance calibration, alert precision), gate_result.json, reviewer.md. Fail closed with FUTURE_DATA, RIGHTS_BLOCKED, INFEASIBLE, MISSING_COST or INSUFFICIENT_SAMPLE. Fixture Tuesday position observed only Friday; futures roll must not create cash loss. No actual runtime or data supplied.
