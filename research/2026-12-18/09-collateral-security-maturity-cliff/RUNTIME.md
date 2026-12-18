# Proposed runtime — Collateral Security Maturity Coverage Cliff
**QMG-20261218-09 | A — Securities finance | US Treasury collateral | draft design, not implemented**

Not implemented. Planned config: run_id, as_of_utc, source_ids, geography=US Treasury collateral, unit=collateral_security_maturity_cliff, source_license_class, seed, train/holdout windows, costs, constraints, output_dir; model-specific inputs CUSIP,maturity,coupon,lot,pledge,coverage,lead time; issue terms known before planning; no unsettled proceeds counted.

Example future commands (not executable now):
```bash
python -m qmg.research.collateral_security_maturity_cliff.cli validate --config config.yaml
python -m qmg.research.collateral_security_maturity_cliff.cli replay --synthetic --config config.yaml
python -m qmg.research.collateral_security_maturity_cliff.cli evaluate --holdout --config config.yaml
```
Outputs: manifest with source/version/hash, baseline and candidate metrics (shortfall ES, cost; holiday maturity and pending proceeds), evidence ledger, review. Fail closed SOURCE_UNLICENSED, FUTURE_LEAKAGE, INFEASIBLE, MISSING_COST, INSUFFICIENT_HOLDOUT. Budget CPU/memory and latency after implementation; no production runtime.
