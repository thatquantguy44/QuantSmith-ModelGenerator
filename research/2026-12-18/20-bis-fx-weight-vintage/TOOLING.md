# Tooling — BIS Effective FX Weight Vintage Import-Cost Exposure
**QMG-20261218-20 | B — Domestic/global quantitative research | Multi-country including EM | draft design, not implemented**

Proposed libraries: Polars, statsmodels, PyMC. Select compatible versions after synthetic spike, lock hashes and run license/security checks; no versions installed or verified here.

Proposed package qmg.research.bis_fx_weight_vintage: contracts.py (country,partner,weight vintage/release,FX,producer price release; prohibit weights based on future trade years; country holdout), baseline.py (published NEER + AR), model.py (frozen-weight panel distributed lag), policy.py (hard limits), evaluate.py (RMSE, sign stability, country holdout; future weight and inverted FX tests), cli.py. Shared qmg_core.pit.asof_join, qmg_core.sources.check_rights, qmg_core.economics.net_value, qmg_core.evals.paired_holdout, qmg_core.evidence.manifest. Separate public and permissioned adapters; no tokens or raw data logged. Test BIS weights reflect competition not importer-specific exposure; archived weights may be missing. No implemented interfaces claimed.
