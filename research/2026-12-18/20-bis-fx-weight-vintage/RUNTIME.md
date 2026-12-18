# Proposed runtime — BIS Effective FX Weight Vintage Import-Cost Exposure
**QMG-20261218-20 | B — Domestic/global quantitative research | Multi-country including EM | draft design, not implemented**

Not implemented. Planned config: run_id, as_of_utc, source_ids, geography=Multi-country including EM, unit=bis_fx_weight_vintage, source_license_class, seed, train/holdout windows, costs, constraints, output_dir; model-specific inputs country,partner,weight vintage/release,FX,producer price release; prohibit weights based on future trade years; country holdout.

Example future commands (not executable now):
```bash
python -m qmg.research.bis_fx_weight_vintage.cli validate --config config.yaml
python -m qmg.research.bis_fx_weight_vintage.cli replay --synthetic --config config.yaml
python -m qmg.research.bis_fx_weight_vintage.cli evaluate --holdout --config config.yaml
```
Outputs: manifest with source/version/hash, baseline and candidate metrics (RMSE, sign stability, country holdout; future weight and inverted FX tests), evidence ledger, review. Fail closed SOURCE_UNLICENSED, FUTURE_LEAKAGE, INFEASIBLE, MISSING_COST, INSUFFICIENT_HOLDOUT. Budget CPU/memory and latency after implementation; no production runtime.
