# Proposed runtime — Spin-Off Loan Multi-Asset Entitlement Ledger
**QMG-20261218-01 | A — Securities finance | US equities | draft design, not implemented**

Not implemented. Planned config: run_id, as_of_utc, source_ids, geography=US equities, unit=loan_spinoff_entitlement, source_license_class, seed, train/holdout windows, costs, constraints, output_dir; model-specific inputs loan_id,event_id,asset,record date,ratio,settlement IDs; use accepted announcement versions known by decision, never final fractional price before release.

Example future commands (not executable now):
```bash
python -m qmg.research.loan_spinoff_entitlement.cli validate --config config.yaml
python -m qmg.research.loan_spinoff_entitlement.cli replay --synthetic --config config.yaml
python -m qmg.research.loan_spinoff_entitlement.cli evaluate --holdout --config config.yaml
```
Outputs: manifest with source/version/hash, baseline and candidate metrics (unexplained quantity per asset and cost; revised ratio, fraction, duplicate settlement fixtures), evidence ledger, review. Fail closed SOURCE_UNLICENSED, FUTURE_LEAKAGE, INFEASIBLE, MISSING_COST, INSUFFICIENT_HOLDOUT. Budget CPU/memory and latency after implementation; no production runtime.
