# Tooling — Index Dividend Futures Declaration-to-Settlement Bridge
**QMG-20261218-17 | B — Domestic/global quantitative research | US index derivatives | draft design, not implemented**

Proposed libraries: Polars, statsmodels, cvxpy, QuantLib. Select compatible versions after synthetic spike, lock hashes and run license/security checks; no versions installed or verified here.

Proposed package qmg.research.index_dividend_declaration_bridge: contracts.py (index members,divisor,declaration/ex-date,ordinary flag,contract calendar,quote; freeze announcement and membership as-of), baseline.py (trailing seasonal dividend growth), model.py (declared point bridge plus issuer hazard), policy.py (hard limits), evaluate.py (settlement MAE, hedge RMSE, ES; special dividend/rebalance), cli.py. Shared qmg_core.pit.asof_join, qmg_core.sources.check_rights, qmg_core.economics.net_value, qmg_core.evals.paired_holdout, qmg_core.evidence.manifest. Separate public and permissioned adapters; no tokens or raw data logged. Test membership and executable history licensing; declared dividends can change. No implemented interfaces claimed.
