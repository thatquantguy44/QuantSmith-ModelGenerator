# RUNTIME — B15 — US Chapter 11 DIP Priority and Recovery Waterfall
Proposed only; commands do not exist.
```bash
python -m qmg.research.dip_recovery_waterfall.cli validate --config config.yaml
python -m qmg.research.dip_recovery_waterfall.cli replay --synthetic --config config.yaml
python -m qmg.research.dip_recovery_waterfall.cli evaluate --holdout --config config.yaml
```
Config: run_id, as_of_utc, source_ids, source_license, immutable vintage, decision_clock, train/holdout, costs, capacity_limits, seed, output_dir; domain schema case docket, motion/order date, DIP amount/priority, claims, asset scenario, confirmed plan and distributions. Specific clock: Only orders/documents publicly available by valuation date; distinguish motion from granted order; labels mature after actual distribution.
Outputs: run_manifest.json, source_ledger.json, matched_baseline.json, candidate_metrics.json (recovery MAE pp, interval coverage, extraction precision), gate_result.json, reviewer.md. Fail closed with FUTURE_DATA, RIGHTS_BLOCKED, INFEASIBLE, MISSING_COST or INSUFFICIENT_SAMPLE. Fixture motion denied, same-rank pro rata, sealed document absent. No actual runtime or data supplied.
