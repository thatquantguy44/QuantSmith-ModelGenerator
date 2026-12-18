# Tooling — US Bank CRE Repricing versus Maturity Wall
**QMG-20261218-19 | B — Domestic/global quantitative research | US regional bank credit | draft design, not implemented**

Proposed libraries: Polars, statsmodels, PyMC. Select compatible versions after synthetic spike, lock hashes and run license/security checks; no versions installed or verified here.

Proposed package qmg.research.bank_cre_repricing_wall: contracts.py (bank,quarter,release,CRE class,disclosed reset/maturity,delinquency,macro; accepted filing only; failed/merged banks retained), baseline.py (CRE/assets and historic delinquency), model.py (interval stress features + logistic panel), policy.py (hard limits), evaluate.py (Brier, calibration, tail recall; missing maturities and failed banks), cli.py. Shared qmg_core.pit.asof_join, qmg_core.sources.check_rights, qmg_core.economics.net_value, qmg_core.evals.paired_holdout, qmg_core.evidence.manifest. Separate public and permissioned adapters; no tokens or raw data logged. Test aggregate Call Reports lack loan terms/NOI; do not infer exact maturity. No implemented interfaces claimed.
