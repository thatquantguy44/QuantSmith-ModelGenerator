# Proposed runtime — Municipal Tax-Equivalent Crossover Curve
**QMG-20261218-16 | B — Domestic/global quantitative research | US munis/Treasuries | draft design, not implemented**

Not implemented. Planned config: run_id, as_of_utc, source_ids, geography=US munis/Treasuries, unit=muni_tax_crossover, source_license_class, seed, train/holdout windows, costs, constraints, output_dir; model-specific inputs CUSIP,trade time,yield convention,call schedule,tax status,curve,bid/ask; known terms and quotes only; no future corrections.

Example future commands (not executable now):
```bash
python -m qmg.research.muni_tax_crossover.cli validate --config config.yaml
python -m qmg.research.muni_tax_crossover.cli replay --synthetic --config config.yaml
python -m qmg.research.muni_tax_crossover.cli evaluate --holdout --config config.yaml
```
Outputs: manifest with source/version/hash, baseline and candidate metrics (net yield error, tracking risk, turnover; AMT/taxable munis and call fixtures), evidence ledger, review. Fail closed SOURCE_UNLICENSED, FUTURE_LEAKAGE, INFEASIBLE, MISSING_COST, INSUFFICIENT_HOLDOUT. Budget CPU/memory and latency after implementation; no production runtime.
