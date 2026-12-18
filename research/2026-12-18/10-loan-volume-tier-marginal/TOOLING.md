# Tooling — Tiered Securities-Loan Fee Schedule Marginal Economics
**QMG-20261218-10 | A — Securities finance | US/EU lending | draft design, not implemented**

Proposed libraries: Decimal, OR-Tools, Polars, Hypothesis. Select compatible versions after synthetic spike, lock hashes and run license/security checks; no versions installed or verified here.

Proposed package qmg.research.loan_volume_tier_marginal: contracts.py (schedule,scope,volume units,tiers,rule type,effective version,balances; freeze before allocation; final realized volumes only outcome), baseline.py (flat mean fee), model.py (piecewise fee ledger and allocation), policy.py (hard limits), evaluate.py (marginal contribution and exact reconciliation; boundary, all-volume drop, overlap), cli.py. Shared qmg_core.pit.asof_join, qmg_core.sources.check_rights, qmg_core.economics.net_value, qmg_core.evals.paired_holdout, qmg_core.evidence.manifest. Separate public and permissioned adapters; no tokens or raw data logged. Test hypothetical structures; scope and legal approval critical. No implemented interfaces claimed.
