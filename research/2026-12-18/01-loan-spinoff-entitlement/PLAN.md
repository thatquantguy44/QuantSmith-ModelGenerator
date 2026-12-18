# Implementation plan — Spin-Off Loan Multi-Asset Entitlement Ledger
**QMG-20261218-01 | A — Securities finance | US equities | draft design, not implemented**

**Pipeline:** source adapters → temporal schema → loan-spinoff-entitlement features → parent-only quantity reconciliation → rational arithmetic multi-asset ledger → matched replay → evidence review.

loan_id,event_id,asset,record date,ratio,settlement IDs; use accepted announcement versions known by decision, never final fractional price before release. Store observed_at, published_at, available_at, decision_at, source_id, immutable vintage, license class. Reject unknown or future availability; do not backfill corrections into earlier decisions.

Define schema from the specific data fields above; retain missingness and reason codes. Fit/train only on past windows; select hyperparameters on validation, then freeze holdout. For deterministic engines use synthetic boundary fixtures first. Compare advanced SMT-verified obligation DAG only after initial model, with complexity ablation. Do not assume data exists because a public portal is available.

Modules: contracts.py validates fields; baseline.py implements comparator; model.py implements candidate; policy.py enforces eligibility and costs; evaluate.py produces unexplained quantity per asset and cost; revised ratio, fraction, duplicate settlement fixtures. Reject custodian distribution need not equal contractual borrower obligation. Track REQ-001..004 via TASKS. Rollback to baseline; no automatic deployment.
