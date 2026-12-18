# Implementation plan — Repo Ex-Coupon Collateral Coverage Discontinuity
**QMG-20261218-02 | A — Securities finance | US/UK bonds | draft design, not implemented**

**Pipeline:** source adapters → temporal schema → repo-excoupon-coverage features → clean price or stale dirty mark → coupon-state coverage ledger → matched replay → evidence review.

bond, coupon schedule, price convention, ex-date, receivable status, haircut; as-of approved terms and marks before margin run. Store observed_at, published_at, available_at, decision_at, source_id, immutable vintage, license class. Reject unknown or future availability; do not backfill corrections into earlier decisions.

Define schema from the specific data fields above; retain missingness and reason codes. Fit/train only on past windows; select hyperparameters on validation, then freeze holdout. For deterministic engines use synthetic boundary fixtures first. Compare advanced scenario bounds for delayed coupon receipts only after initial model, with complexity ablation. Do not assume data exists because a public portal is available.

Modules: contracts.py validates fields; baseline.py implements comparator; model.py implements candidate; policy.py enforces eligibility and costs; evaluate.py produces false alerts, missed deficits and cent reconciliation; negative AI where allowed and double count fixtures. Reject coupon receipt/ownership and ex-date conventions differ. Track REQ-001..004 via TASKS. Rollback to baseline; no automatic deployment.
