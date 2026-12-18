# Tooling — US Continuing-Lease Shelter Inflation Cohort Filter
**QMG-20261218-18 | B — Domestic/global quantitative research | US inflation and rates | draft design, not implemented**

Proposed libraries: scipy, statsmodels, PyMC. Select compatible versions after synthetic spike, lock hashes and run license/security checks; no versions installed or verified here.

Proposed package qmg.research.us_shelter_cohort_filter: contracts.py (reference month,first release,CPI rent/OER,proxy vintage; monthly decisions after release; freeze lag weights before holdout), baseline.py (AR(3) and raw new-rent proxy), model.py (nonnegative distributed lag), policy.py (hard limits), evaluate.py (six-month RMSE, coverage; release delay and regime breaks), cli.py. Shared qmg_core.pit.asof_join, qmg_core.sources.check_rights, qmg_core.economics.net_value, qmg_core.evals.paired_holdout, qmg_core.evidence.manifest. Separate public and permissioned adapters; no tokens or raw data logged. Test new renters not continuing renters; seasonal adjustment revisions. No implemented interfaces claimed.
