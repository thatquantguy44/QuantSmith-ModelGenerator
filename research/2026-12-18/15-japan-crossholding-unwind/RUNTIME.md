# Proposed runtime — Japanese Cross-Shareholding Unwind and Free-Float Supply
**QMG-20261218-15 | B — Domestic/global quantitative research | Japan equities | draft design, not implemented**

Not implemented. Planned config: run_id, as_of_utc, source_ids, geography=Japan equities, unit=japan_crossholding_unwind, source_license_class, seed, train/holdout windows, costs, constraints, output_dir; model-specific inputs issuer,holder,report,share count,classification,release,split; freeze ownership and listing universe at decision.

Example future commands (not executable now):
```bash
python -m qmg.research.japan_crossholding_unwind.cli validate --config config.yaml
python -m qmg.research.japan_crossholding_unwind.cli replay --synthetic --config config.yaml
python -m qmg.research.japan_crossholding_unwind.cli evaluate --holdout --config config.yaml
```
Outputs: manifest with source/version/hash, baseline and candidate metrics (MAE, edge precision; merger/split/placebo), evidence ledger, review. Fail closed SOURCE_UNLICENSED, FUTURE_LEAKAGE, INFEASIBLE, MISSING_COST, INSUFFICIENT_HOLDOUT. Budget CPU/memory and latency after implementation; no production runtime.
