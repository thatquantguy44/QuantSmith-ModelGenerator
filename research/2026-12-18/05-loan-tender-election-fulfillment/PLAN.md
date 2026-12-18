# Implementation plan — Voluntary Tender Election Fulfillment on Open Loans
**QMG-20261218-05 | A — Securities finance | US/EU equity lending | draft design, not implemented**

**Pipeline:** source adapters → temporal schema → loan-tender-election-fulfillment features → first-come recall → deadline min-cost flow → matched replay → evidence review.

election,loan,owner authorization,option,cutoff,return ack,settlement; proration only when released; decisions before approved deadline. Store observed_at, published_at, available_at, decision_at, source_id, immutable vintage, license class. Reject unknown or future availability; do not backfill corrections into earlier decisions.

Define schema from the specific data fields above; retain missingness and reason codes. Fit/train only on past windows; select hyperparameters on validation, then freeze holdout. For deterministic engines use synthetic boundary fixtures first. Compare advanced stochastic completion and tender proration only after initial model, with complexity ablation. Do not assume data exists because a public portal is available.

Modules: contracts.py validates fields; baseline.py implements comparator; model.py implements candidate; policy.py enforces eligibility and costs; evaluate.py produces weighted unmet, expense, deadlines; revoked election and revised cutoff. Reject tender eligibility and acceptance distinct; no overrides. Track REQ-001..004 via TASKS. Rollback to baseline; no automatic deployment.
