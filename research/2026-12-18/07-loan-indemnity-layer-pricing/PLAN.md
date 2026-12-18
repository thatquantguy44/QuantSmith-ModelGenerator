# Implementation plan — Securities Loan Indemnity Deductible Attachment
**QMG-20261218-07 | A — Securities finance | US agency lending | draft design, not implemented**

**Pipeline:** source adapters → temporal schema → loan-indemnity-layer-pricing features → proportional notional cost → payout waterfall Monte Carlo → matched replay → evidence review.

coverage ID, exclusions, limits, loss definition, collateral closeout; known approved scope before quote; realized loss labels later. Store observed_at, published_at, available_at, decision_at, source_id, immutable vintage, license class. Reject unknown or future availability; do not backfill corrections into earlier decisions.

Define schema from the specific data fields above; retain missingness and reason codes. Fit/train only on past windows; select hyperparameters on validation, then freeze holdout. For deterministic engines use synthetic boundary fixtures first. Compare advanced robust tail allocation with sparse-loss bounds only after initial model, with complexity ablation. Do not assume data exists because a public portal is available.

Modules: contracts.py validates fields; baseline.py implements comparator; model.py implements candidate; policy.py enforces eligibility and costs; evaluate.py produces payout exactness, stress MAE; exclusions and exhausted aggregate limit. Reject deductibles are hypothetical contract terms, not universal market features. Track REQ-001..004 via TASKS. Rollback to baseline; no automatic deployment.
