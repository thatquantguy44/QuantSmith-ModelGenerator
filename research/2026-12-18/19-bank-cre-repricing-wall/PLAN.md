# Implementation plan — US Bank CRE Repricing versus Maturity Wall
**QMG-20261218-19 | B — Domestic/global quantitative research | US regional bank credit | draft design, not implemented**

**Pipeline:** source adapters → temporal schema → bank-cre-repricing-wall features → CRE/assets and historic delinquency → interval stress features + logistic panel → matched replay → evidence review.

bank,quarter,release,CRE class,disclosed reset/maturity,delinquency,macro; accepted filing only; failed/merged banks retained. Store observed_at, published_at, available_at, decision_at, source_id, immutable vintage, license class. Reject unknown or future availability; do not backfill corrections into earlier decisions.

Define schema from the specific data fields above; retain missingness and reason codes. Fit/train only on past windows; select hyperparameters on validation, then freeze holdout. For deterministic engines use synthetic boundary fixtures first. Compare advanced hierarchical competing-risk refinancing only after initial model, with complexity ablation. Do not assume data exists because a public portal is available.

Modules: contracts.py validates fields; baseline.py implements comparator; model.py implements candidate; policy.py enforces eligibility and costs; evaluate.py produces Brier, calibration, tail recall; missing maturities and failed banks. Reject aggregate Call Reports lack loan terms/NOI; do not infer exact maturity. Track REQ-001..004 via TASKS. Rollback to baseline; no automatic deployment.
