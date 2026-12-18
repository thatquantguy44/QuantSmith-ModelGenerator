# Proposed runtime — EU ETS Free Allocation Shortfall and Industrial Margin
**QMG-20261218-13 | B — Domestic/global quantitative research | EU industrial equities/credit | draft design, not implemented**

Not implemented. Planned config: run_id, as_of_utc, source_ids, geography=EU industrial equities/credit, unit=eu_ets_allocation_shortfall, source_license_class, seed, train/holdout windows, costs, constraints, output_dir; model-specific inputs installation,operator,parent vintage,verified emissions,allocation,publication date,price; freeze ownership and released amounts.

Example future commands (not executable now):
```bash
python -m qmg.research.eu_ets_allocation_shortfall.cli validate --config config.yaml
python -m qmg.research.eu_ets_allocation_shortfall.cli replay --synthetic --config config.yaml
python -m qmg.research.eu_ets_allocation_shortfall.cli evaluate --holdout --config config.yaml
```
Outputs: manifest with source/version/hash, baseline and candidate metrics (margin MAE, mapping precision, coverage; operator sale and delay), evidence ledger, review. Fail closed SOURCE_UNLICENSED, FUTURE_LEAKAGE, INFEASIBLE, MISSING_COST, INSUFFICIENT_HOLDOUT. Budget CPU/memory and latency after implementation; no production runtime.
