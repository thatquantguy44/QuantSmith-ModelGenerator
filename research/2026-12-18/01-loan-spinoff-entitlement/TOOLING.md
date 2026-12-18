# Tooling — Spin-Off Loan Multi-Asset Entitlement Ledger
**QMG-20261218-01 | A — Securities finance | US equities | draft design, not implemented**

Proposed libraries: Decimal, fractions, Polars, Hypothesis, Z3. Select compatible versions after synthetic spike, lock hashes and run license/security checks; no versions installed or verified here.

Proposed package qmg.research.loan_spinoff_entitlement: contracts.py (loan_id,event_id,asset,record date,ratio,settlement IDs; use accepted announcement versions known by decision, never final fractional price before release), baseline.py (parent-only quantity reconciliation), model.py (rational arithmetic multi-asset ledger), policy.py (hard limits), evaluate.py (unexplained quantity per asset and cost; revised ratio, fraction, duplicate settlement fixtures), cli.py. Shared qmg_core.pit.asof_join, qmg_core.sources.check_rights, qmg_core.economics.net_value, qmg_core.evals.paired_holdout, qmg_core.evidence.manifest. Separate public and permissioned adapters; no tokens or raw data logged. Test custodian distribution need not equal contractual borrower obligation. No implemented interfaces claimed.
