# Tooling — Municipal Tax-Equivalent Crossover Curve
**QMG-20261218-16 | B — Domestic/global quantitative research | US munis/Treasuries | draft design, not implemented**

Proposed libraries: QuantLib, cvxpy, Polars. Select compatible versions after synthetic spike, lock hashes and run license/security checks; no versions installed or verified here.

Proposed package qmg.research.muni_tax_crossover: contracts.py (CUSIP,trade time,yield convention,call schedule,tax status,curve,bid/ask; known terms and quotes only; no future corrections), baseline.py (nominal muni/Treasury ratio), model.py (matched key-rate/call-adjusted curve), policy.py (hard limits), evaluate.py (net yield error, tracking risk, turnover; AMT/taxable munis and call fixtures), cli.py. Shared qmg_core.pit.asof_join, qmg_core.sources.check_rights, qmg_core.economics.net_value, qmg_core.evals.paired_holdout, qmg_core.evidence.manifest. Separate public and permissioned adapters; no tokens or raw data logged. Test tax rates heterogeneous; public trades not executable quotes. No implemented interfaces claimed.
