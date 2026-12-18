# Tooling — EU ETS Free Allocation Shortfall and Industrial Margin
**QMG-20261218-13 | B — Domestic/global quantitative research | EU industrial equities/credit | draft design, not implemented**

Proposed libraries: Polars, networkx, statsmodels, cvxpy. Select compatible versions after synthetic spike, lock hashes and run license/security checks; no versions installed or verified here.

Proposed package qmg.research.eu_ets_allocation_shortfall: contracts.py (installation,operator,parent vintage,verified emissions,allocation,publication date,price; freeze ownership and released amounts), baseline.py (gross emissions × carbon price), model.py (exposure intervals and panel), policy.py (hard limits), evaluate.py (margin MAE, mapping precision, coverage; operator sale and delay), cli.py. Shared qmg_core.pit.asof_join, qmg_core.sources.check_rights, qmg_core.economics.net_value, qmg_core.evals.paired_holdout, qmg_core.evidence.manifest. Separate public and permissioned adapters; no tokens or raw data logged. Test registry not hedge or allowance bank data; no forced zero inventories. No implemented interfaces claimed.
