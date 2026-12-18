# Proposed runtime — German Unfilled Order Coverage and Industrial Revenue
**QMG-20261218-12 | B — Domestic/global quantitative research | Germany/EU industrial equities | draft design, not implemented**

Not implemented. Planned config: run_id, as_of_utc, source_ids, geography=Germany/EU industrial equities, unit=german_order_backlog_coverage, source_license_class, seed, train/holdout windows, costs, constraints, output_dir; model-specific inputs sector,month,release,backlog,turnover,orders,price adjustment,vintage; join release time to next session; prior issuer exposures.

Example future commands (not executable now):
```bash
python -m qmg.research.german_order_backlog_coverage.cli validate --config config.yaml
python -m qmg.research.german_order_backlog_coverage.cli replay --synthetic --config config.yaml
python -m qmg.research.german_order_backlog_coverage.cli evaluate --holdout --config config.yaml
```
Outputs: manifest with source/version/hash, baseline and candidate metrics (MAE, sector holdout; incompatible units and future revisions), evidence ledger, review. Fail closed SOURCE_UNLICENSED, FUTURE_LEAKAGE, INFEASIBLE, MISSING_COST, INSUFFICIENT_HOLDOUT. Budget CPU/memory and latency after implementation; no production runtime.
