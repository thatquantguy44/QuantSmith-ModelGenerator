# Proposed runtime — SOMA Small-Value Exercise Demand Decontamination
**QMG-20261218-04 | A — Securities finance | US Treasury lending | draft design, not implemented**

Not implemented. Planned config: run_id, as_of_utc, source_ids, geography=US Treasury lending, unit=soma_exercise_decontamination, source_license_class, seed, train/holdout windows, costs, constraints, output_dir; model-specific inputs operation_id,CUSIP,submission,acceptance,availability,type,announcement and result time; version amended dates; abstain on unknown type.

Example future commands (not executable now):
```bash
python -m qmg.research.soma_exercise_decontamination.cli validate --config config.yaml
python -m qmg.research.soma_exercise_decontamination.cli replay --synthetic --config config.yaml
python -m qmg.research.soma_exercise_decontamination.cli evaluate --holdout --config config.yaml
```
Outputs: manifest with source/version/hash, baseline and candidate metrics (alert false-positive, pinball loss, tag precision 98%; same-day dual auctions and reschedule), evidence ledger, review. Fail closed SOURCE_UNLICENSED, FUTURE_LEAKAGE, INFEASIBLE, MISSING_COST, INSUFFICIENT_HOLDOUT. Budget CPU/memory and latency after implementation; no production runtime.
