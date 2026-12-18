# Proposed runtime — Tiered Securities-Loan Fee Schedule Marginal Economics
**QMG-20261218-10 | A — Securities finance | US/EU lending | draft design, not implemented**

Not implemented. Planned config: run_id, as_of_utc, source_ids, geography=US/EU lending, unit=loan_volume_tier_marginal, source_license_class, seed, train/holdout windows, costs, constraints, output_dir; model-specific inputs schedule,scope,volume units,tiers,rule type,effective version,balances; freeze before allocation; final realized volumes only outcome.

Example future commands (not executable now):
```bash
python -m qmg.research.loan_volume_tier_marginal.cli validate --config config.yaml
python -m qmg.research.loan_volume_tier_marginal.cli replay --synthetic --config config.yaml
python -m qmg.research.loan_volume_tier_marginal.cli evaluate --holdout --config config.yaml
```
Outputs: manifest with source/version/hash, baseline and candidate metrics (marginal contribution and exact reconciliation; boundary, all-volume drop, overlap), evidence ledger, review. Fail closed SOURCE_UNLICENSED, FUTURE_LEAKAGE, INFEASIBLE, MISSING_COST, INSUFFICIENT_HOLDOUT. Budget CPU/memory and latency after implementation; no production runtime.
