# Proposed runtime — Index Dividend Futures Declaration-to-Settlement Bridge
**QMG-20261218-17 | B — Domestic/global quantitative research | US index derivatives | draft design, not implemented**

Not implemented. Planned config: run_id, as_of_utc, source_ids, geography=US index derivatives, unit=index_dividend_declaration_bridge, source_license_class, seed, train/holdout windows, costs, constraints, output_dir; model-specific inputs index members,divisor,declaration/ex-date,ordinary flag,contract calendar,quote; freeze announcement and membership as-of.

Example future commands (not executable now):
```bash
python -m qmg.research.index_dividend_declaration_bridge.cli validate --config config.yaml
python -m qmg.research.index_dividend_declaration_bridge.cli replay --synthetic --config config.yaml
python -m qmg.research.index_dividend_declaration_bridge.cli evaluate --holdout --config config.yaml
```
Outputs: manifest with source/version/hash, baseline and candidate metrics (settlement MAE, hedge RMSE, ES; special dividend/rebalance), evidence ledger, review. Fail closed SOURCE_UNLICENSED, FUTURE_LEAKAGE, INFEASIBLE, MISSING_COST, INSUFFICIENT_HOLDOUT. Budget CPU/memory and latency after implementation; no production runtime.
