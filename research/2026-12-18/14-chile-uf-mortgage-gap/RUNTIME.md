# Proposed runtime — Chile UF Mortgage Indexation Asset-Liability Gap
**QMG-20261218-14 | B — Domestic/global quantitative research | Chile bank credit and CLP rates | draft design, not implemented**

Not implemented. Planned config: run_id, as_of_utc, source_ids, geography=Chile bank credit and CLP rates, unit=chile_uf_mortgage_gap, source_license_class, seed, train/holdout windows, costs, constraints, output_dir; model-specific inputs bank,quarter,UF asset/liability,announced daily path,NII,curve; use monthly schedule only after publication and filing as-of.

Example future commands (not executable now):
```bash
python -m qmg.research.chile_uf_mortgage_gap.cli validate --config config.yaml
python -m qmg.research.chile_uf_mortgage_gap.cli replay --synthetic --config config.yaml
python -m qmg.research.chile_uf_mortgage_gap.cli evaluate --holdout --config config.yaml
```
Outputs: manifest with source/version/hash, baseline and candidate metrics (NII MAE and stress calibration; unpublished UF schedule test), evidence ledger, review. Fail closed SOURCE_UNLICENSED, FUTURE_LEAKAGE, INFEASIBLE, MISSING_COST, INSUFFICIENT_HOLDOUT. Budget CPU/memory and latency after implementation; no production runtime.
