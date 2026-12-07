# RUNTIME — A09 — DvP Settlement Gridlock Cycle Feasibility
Proposed only; commands do not exist.
```bash
python -m qmg.research.dvp_gridlock_cycle.cli validate --config config.yaml
python -m qmg.research.dvp_gridlock_cycle.cli replay --synthetic --config config.yaml
python -m qmg.research.dvp_gridlock_cycle.cli evaluate --holdout --config config.yaml
```
Config: run_id, as_of_utc, source_ids, source_license, immutable vintage, decision_clock, train/holdout, costs, capacity_limits, seed, output_dir; domain schema obligation edge, cash USD, security ID, shares, deadlines, balances, platform capability, legal netting permission. Specific clock: At settlement decision use confirmed balances and currently accepted instructions; atomic cycles only when platform explicitly supports them.
Outputs: run_manifest.json, source_ledger.json, matched_baseline.json, candidate_metrics.json (peak prefund, weighted lateness, throughput, invariant violations), gate_result.json, reviewer.md. Fail closed with FUTURE_DATA, RIGHTS_BLOCKED, INFEASIBLE, MISSING_COST or INSUFFICIENT_SAMPLE. Fixture three-node cash cycle but one leg lacks securities; reject non-atomic platform. No actual runtime or data supplied.
