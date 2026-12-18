# Tooling — Repo Ex-Coupon Collateral Coverage Discontinuity
**QMG-20261218-02 | A — Securities finance | US/UK bonds | draft design, not implemented**

Proposed libraries: QuantLib, Decimal, Polars, Hypothesis. Select compatible versions after synthetic spike, lock hashes and run license/security checks; no versions installed or verified here.

Proposed package qmg.research.repo_excoupon_coverage: contracts.py (bond, coupon schedule, price convention, ex-date, receivable status, haircut; as-of approved terms and marks before margin run), baseline.py (clean price or stale dirty mark), model.py (coupon-state coverage ledger), policy.py (hard limits), evaluate.py (false alerts, missed deficits and cent reconciliation; negative AI where allowed and double count fixtures), cli.py. Shared qmg_core.pit.asof_join, qmg_core.sources.check_rights, qmg_core.economics.net_value, qmg_core.evals.paired_holdout, qmg_core.evidence.manifest. Separate public and permissioned adapters; no tokens or raw data logged. Test coupon receipt/ownership and ex-date conventions differ. No implemented interfaces claimed.
