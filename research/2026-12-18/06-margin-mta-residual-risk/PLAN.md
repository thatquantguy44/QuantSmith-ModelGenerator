# Implementation plan — Margin Minimum Transfer Amount Residual Risk
**QMG-20261218-06 | A — Securities finance | US/EU bilateral SFT | draft design, not implemented**

**Pipeline:** source adapters → temporal schema → margin-mta-residual-risk features → call whenever eligible threshold reached → discrete-event residual ledger → matched replay → evidence review.

agreement,threshold,MTA,rounding,marks,call and settlement timestamps; approved version only, pending call not settled. Store observed_at, published_at, available_at, decision_at, source_id, immutable vintage, license class. Reject unknown or future availability; do not backfill corrections into earlier decisions.

Define schema from the specific data fields above; retain missingness and reason codes. Fit/train only on past windows; select hyperparameters on validation, then freeze holdout. For deterministic engines use synthetic boundary fixtures first. Compare advanced constrained MDP with settlement lag only after initial model, with complexity ablation. Do not assume data exists because a public portal is available.

Modules: contracts.py validates fields; baseline.py implements comparator; model.py implements candidate; policy.py enforces eligibility and costs; evaluate.py produces cost, uncovered ES, reconciliation; threshold equality, negative return, rounding to zero. Reject contract rules differ; no discretionary delay of required calls. Track REQ-001..004 via TASKS. Rollback to baseline; no automatic deployment.
