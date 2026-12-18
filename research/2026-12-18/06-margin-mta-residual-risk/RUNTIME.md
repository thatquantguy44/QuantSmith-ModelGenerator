# Proposed runtime — Margin Minimum Transfer Amount Residual Risk
**QMG-20261218-06 | A — Securities finance | US/EU bilateral SFT | draft design, not implemented**

Not implemented. Planned config: run_id, as_of_utc, source_ids, geography=US/EU bilateral SFT, unit=margin_mta_residual_risk, source_license_class, seed, train/holdout windows, costs, constraints, output_dir; model-specific inputs agreement,threshold,MTA,rounding,marks,call and settlement timestamps; approved version only, pending call not settled.

Example future commands (not executable now):
```bash
python -m qmg.research.margin_mta_residual_risk.cli validate --config config.yaml
python -m qmg.research.margin_mta_residual_risk.cli replay --synthetic --config config.yaml
python -m qmg.research.margin_mta_residual_risk.cli evaluate --holdout --config config.yaml
```
Outputs: manifest with source/version/hash, baseline and candidate metrics (cost, uncovered ES, reconciliation; threshold equality, negative return, rounding to zero), evidence ledger, review. Fail closed SOURCE_UNLICENSED, FUTURE_LEAKAGE, INFEASIBLE, MISSING_COST, INSUFFICIENT_HOLDOUT. Budget CPU/memory and latency after implementation; no production runtime.
