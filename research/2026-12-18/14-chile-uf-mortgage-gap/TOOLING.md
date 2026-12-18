# Tooling — Chile UF Mortgage Indexation Asset-Liability Gap
**QMG-20261218-14 | B — Domestic/global quantitative research | Chile bank credit and CLP rates | draft design, not implemented**

Proposed libraries: Polars, statsmodels, scipy. Select compatible versions after synthetic spike, lock hashes and run license/security checks; no versions installed or verified here.

Proposed package qmg.research.chile_uf_mortgage_gap: contracts.py (bank,quarter,UF asset/liability,announced daily path,NII,curve; use monthly schedule only after publication and filing as-of), baseline.py (nominal rates and loan growth), model.py (indexation-aware distributed lag), policy.py (hard limits), evaluate.py (NII MAE and stress calibration; unpublished UF schedule test), cli.py. Shared qmg_core.pit.asof_join, qmg_core.sources.check_rights, qmg_core.economics.net_value, qmg_core.evals.paired_holdout, qmg_core.evidence.manifest. Separate public and permissioned adapters; no tokens or raw data logged. Test hedges, repricing and accounting detail may be missing. No implemented interfaces claimed.
