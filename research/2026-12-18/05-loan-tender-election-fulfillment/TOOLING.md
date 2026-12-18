# Tooling — Voluntary Tender Election Fulfillment on Open Loans
**QMG-20261218-05 | A — Securities finance | US/EU equity lending | draft design, not implemented**

Proposed libraries: OR-Tools, SimPy, Polars, lifelines. Select compatible versions after synthetic spike, lock hashes and run license/security checks; no versions installed or verified here.

Proposed package qmg.research.loan_tender_election_fulfillment: contracts.py (election,loan,owner authorization,option,cutoff,return ack,settlement; proration only when released; decisions before approved deadline), baseline.py (first-come recall), model.py (deadline min-cost flow), policy.py (hard limits), evaluate.py (weighted unmet, expense, deadlines; revoked election and revised cutoff), cli.py. Shared qmg_core.pit.asof_join, qmg_core.sources.check_rights, qmg_core.economics.net_value, qmg_core.evals.paired_holdout, qmg_core.evidence.manifest. Separate public and permissioned adapters; no tokens or raw data logged. Test tender eligibility and acceptance distinct; no overrides. No implemented interfaces claimed.
