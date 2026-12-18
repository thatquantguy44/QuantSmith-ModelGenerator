# Proposed runtime — Stock Compensation Net Dilution versus Buyback Offset
**QMG-20261218-11 | B — Domestic/global quantitative research | US equities | draft design, not implemented**

Not implemented. Planned config: run_id, as_of_utc, source_ids, geography=US equities, unit=sbc_buyback_net_dilution, source_license_class, seed, train/holdout windows, costs, constraints, output_dir; model-specific inputs issuer,accession,period,end shares,repurchased shares,award settlement,split factor; accepted filing before next-session decision, preserve restatements.

Example future commands (not executable now):
```bash
python -m qmg.research.sbc_buyback_net_dilution.cli validate --config config.yaml
python -m qmg.research.sbc_buyback_net_dilution.cli replay --synthetic --config config.yaml
python -m qmg.research.sbc_buyback_net_dilution.cli evaluate --holdout --config config.yaml
```
Outputs: manifest with source/version/hash, baseline and candidate metrics (MAE, residual, evidence precision 98%; split and treasury retirement), evidence ledger, review. Fail closed SOURCE_UNLICENSED, FUTURE_LEAKAGE, INFEASIBLE, MISSING_COST, INSUFFICIENT_HOLDOUT. Budget CPU/memory and latency after implementation; no production runtime.
