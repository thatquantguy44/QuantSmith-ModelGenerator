# Tooling — Collateral Security Maturity Coverage Cliff
**QMG-20261218-09 | A — Securities finance | US Treasury collateral | draft design, not implemented**

Proposed libraries: cvxpy, HiGHS, Polars, SimPy. Select compatible versions after synthetic spike, lock hashes and run license/security checks; no versions installed or verified here.

Proposed package qmg.research.collateral_security_maturity_cliff: contracts.py (CUSIP,maturity,coupon,lot,pledge,coverage,lead time; issue terms known before planning; no unsettled proceeds counted), baseline.py (replace on maturity day), model.py (time-expanded LP ladder), policy.py (hard limits), evaluate.py (shortfall ES, cost; holiday maturity and pending proceeds), cli.py. Shared qmg_core.pit.asof_join, qmg_core.sources.check_rights, qmg_core.economics.net_value, qmg_core.evals.paired_holdout, qmg_core.evidence.manifest. Separate public and permissioned adapters; no tokens or raw data logged. Test public Treasury stock not pledged inventory; contract rights differ. No implemented interfaces claimed.
