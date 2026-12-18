# Tooling — German Unfilled Order Coverage and Industrial Revenue
**QMG-20261218-12 | B — Domestic/global quantitative research | Germany/EU industrial equities | draft design, not implemented**

Proposed libraries: statsmodels, PyMC, Polars. Select compatible versions after synthetic spike, lock hashes and run license/security checks; no versions installed or verified here.

Proposed package qmg.research.german_order_backlog_coverage: contracts.py (sector,month,release,backlog,turnover,orders,price adjustment,vintage; join release time to next session; prior issuer exposures), baseline.py (lagged orders and production), model.py (mixed-frequency distributed lag), policy.py (hard limits), evaluate.py (MAE, sector holdout; incompatible units and future revisions), cli.py. Shared qmg_core.pit.asof_join, qmg_core.sources.check_rights, qmg_core.economics.net_value, qmg_core.evals.paired_holdout, qmg_core.evidence.manifest. Separate public and permissioned adapters; no tokens or raw data logged. Test indices not additive; residual is not observed cancellations. No implemented interfaces claimed.
