# Tooling — Stock Compensation Net Dilution versus Buyback Offset
**QMG-20261218-11 | B — Domestic/global quantitative research | US equities | draft design, not implemented**

Proposed libraries: Polars, DuckDB, statsmodels, lxml. Select compatible versions after synthetic spike, lock hashes and run license/security checks; no versions installed or verified here.

Proposed package qmg.research.sbc_buyback_net_dilution: contracts.py (issuer,accession,period,end shares,repurchased shares,award settlement,split factor; accepted filing before next-session decision, preserve restatements), baseline.py (buyback yield and lagged share growth), model.py (accession-aware share bridge + panel regression), policy.py (hard limits), evaluate.py (MAE, residual, evidence precision 98%; split and treasury retirement), cli.py. Shared qmg_core.pit.asof_join, qmg_core.sources.check_rights, qmg_core.economics.net_value, qmg_core.evals.paired_holdout, qmg_core.evidence.manifest. Separate public and permissioned adapters; no tokens or raw data logged. Test SBC expense not shares; weighted-average versus endpoint distinction. No implemented interfaces claimed.
