# Proposed runtime — US Bank CRE Repricing versus Maturity Wall
**QMG-20261218-19 | B — Domestic/global quantitative research | US regional bank credit | draft design, not implemented**

Not implemented. Planned config: run_id, as_of_utc, source_ids, geography=US regional bank credit, unit=bank_cre_repricing_wall, source_license_class, seed, train/holdout windows, costs, constraints, output_dir; model-specific inputs bank,quarter,release,CRE class,disclosed reset/maturity,delinquency,macro; accepted filing only; failed/merged banks retained.

Example future commands (not executable now):
```bash
python -m qmg.research.bank_cre_repricing_wall.cli validate --config config.yaml
python -m qmg.research.bank_cre_repricing_wall.cli replay --synthetic --config config.yaml
python -m qmg.research.bank_cre_repricing_wall.cli evaluate --holdout --config config.yaml
```
Outputs: manifest with source/version/hash, baseline and candidate metrics (Brier, calibration, tail recall; missing maturities and failed banks), evidence ledger, review. Fail closed SOURCE_UNLICENSED, FUTURE_LEAKAGE, INFEASIBLE, MISSING_COST, INSUFFICIENT_HOLDOUT. Budget CPU/memory and latency after implementation; no production runtime.
