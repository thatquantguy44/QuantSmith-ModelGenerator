# Proposed runtime — Securities Loan Indemnity Deductible Attachment
**QMG-20261218-07 | A — Securities finance | US agency lending | draft design, not implemented**

Not implemented. Planned config: run_id, as_of_utc, source_ids, geography=US agency lending, unit=loan_indemnity_layer_pricing, source_license_class, seed, train/holdout windows, costs, constraints, output_dir; model-specific inputs coverage ID, exclusions, limits, loss definition, collateral closeout; known approved scope before quote; realized loss labels later.

Example future commands (not executable now):
```bash
python -m qmg.research.loan_indemnity_layer_pricing.cli validate --config config.yaml
python -m qmg.research.loan_indemnity_layer_pricing.cli replay --synthetic --config config.yaml
python -m qmg.research.loan_indemnity_layer_pricing.cli evaluate --holdout --config config.yaml
```
Outputs: manifest with source/version/hash, baseline and candidate metrics (payout exactness, stress MAE; exclusions and exhausted aggregate limit), evidence ledger, review. Fail closed SOURCE_UNLICENSED, FUTURE_LEAKAGE, INFEASIBLE, MISSING_COST, INSUFFICIENT_HOLDOUT. Budget CPU/memory and latency after implementation; no production runtime.
