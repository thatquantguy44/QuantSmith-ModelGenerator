# Proposed runtime — Pre-Match Settlement Exception Intervention Value
**QMG-20261218-08 | A — Securities finance | US/EU settlements | draft design, not implemented**

Not implemented. Planned config: run_id, as_of_utc, source_ids, geography=US/EU settlements, unit=sft_prematch_intervention_value, source_license_class, seed, train/holdout windows, costs, constraints, output_dir; model-specific inputs instruction,status,reason,arrival,cutoff,action,duration,outcome; freeze at triage; randomize eligible review or log propensities.

Example future commands (not executable now):
```bash
python -m qmg.research.sft_prematch_intervention_value.cli validate --config config.yaml
python -m qmg.research.sft_prematch_intervention_value.cli replay --synthetic --config config.yaml
python -m qmg.research.sft_prematch_intervention_value.cli evaluate --holdout --config config.yaml
```
Outputs: manifest with source/version/hash, baseline and candidate metrics (timely resolutions/hour, net cost; randomized holdout; mandatory and fairness fixtures), evidence ledger, review. Fail closed SOURCE_UNLICENSED, FUTURE_LEAKAGE, INFEASIBLE, MISSING_COST, INSUFFICIENT_HOLDOUT. Budget CPU/memory and latency after implementation; no production runtime.
