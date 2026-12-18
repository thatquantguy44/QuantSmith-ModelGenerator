# Proposed runtime — US Continuing-Lease Shelter Inflation Cohort Filter
**QMG-20261218-18 | B — Domestic/global quantitative research | US inflation and rates | draft design, not implemented**

Not implemented. Planned config: run_id, as_of_utc, source_ids, geography=US inflation and rates, unit=us_shelter_cohort_filter, source_license_class, seed, train/holdout windows, costs, constraints, output_dir; model-specific inputs reference month,first release,CPI rent/OER,proxy vintage; monthly decisions after release; freeze lag weights before holdout.

Example future commands (not executable now):
```bash
python -m qmg.research.us_shelter_cohort_filter.cli validate --config config.yaml
python -m qmg.research.us_shelter_cohort_filter.cli replay --synthetic --config config.yaml
python -m qmg.research.us_shelter_cohort_filter.cli evaluate --holdout --config config.yaml
```
Outputs: manifest with source/version/hash, baseline and candidate metrics (six-month RMSE, coverage; release delay and regime breaks), evidence ledger, review. Fail closed SOURCE_UNLICENSED, FUTURE_LEAKAGE, INFEASIBLE, MISSING_COST, INSUFFICIENT_HOLDOUT. Budget CPU/memory and latency after implementation; no production runtime.
