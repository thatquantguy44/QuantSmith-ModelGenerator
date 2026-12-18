# Tooling — Floating Repo Reset Exposure Hedge
**QMG-20261218-03 | A — Securities finance | US dollar repo | draft design, not implemented**

Proposed libraries: numpy, cvxpy, scipy, QuantLib. Select compatible versions after synthetic spike, lock hashes and run license/security checks; no versions installed or verified here.

Proposed package qmg.research.repo_floating_reset_hedge: contracts.py (reset date, index, lag, notional, day count, futures/OIS bid/ask; only pre-decision quotes and first available fixings), baseline.py (static notional hedge), model.py (constrained least squares reset buckets), policy.py (hard limits), evaluate.py (cash-flow RMSE, ES95, margin; sign reversal and basis shocks), cli.py. Shared qmg_core.pit.asof_join, qmg_core.sources.check_rights, qmg_core.economics.net_value, qmg_core.evals.paired_holdout, qmg_core.evidence.manifest. Separate public and permissioned adapters; no tokens or raw data logged. Test benchmark not equivalent to book funding; hedge may worsen tail. No implemented interfaces claimed.
