# Proposed runtime — Floating Repo Reset Exposure Hedge
**QMG-20261218-03 | A — Securities finance | US dollar repo | draft design, not implemented**

Not implemented. Planned config: run_id, as_of_utc, source_ids, geography=US dollar repo, unit=repo_floating_reset_hedge, source_license_class, seed, train/holdout windows, costs, constraints, output_dir; model-specific inputs reset date, index, lag, notional, day count, futures/OIS bid/ask; only pre-decision quotes and first available fixings.

Example future commands (not executable now):
```bash
python -m qmg.research.repo_floating_reset_hedge.cli validate --config config.yaml
python -m qmg.research.repo_floating_reset_hedge.cli replay --synthetic --config config.yaml
python -m qmg.research.repo_floating_reset_hedge.cli evaluate --holdout --config config.yaml
```
Outputs: manifest with source/version/hash, baseline and candidate metrics (cash-flow RMSE, ES95, margin; sign reversal and basis shocks), evidence ledger, review. Fail closed SOURCE_UNLICENSED, FUTURE_LEAKAGE, INFEASIBLE, MISSING_COST, INSUFFICIENT_HOLDOUT. Budget CPU/memory and latency after implementation; no production runtime.
