# Implementation plan — Municipal Tax-Equivalent Crossover Curve
**QMG-20261218-16 | B — Domestic/global quantitative research | US munis/Treasuries | draft design, not implemented**

**Pipeline:** source adapters → temporal schema → muni-tax-crossover features → nominal muni/Treasury ratio → matched key-rate/call-adjusted curve → matched replay → evidence review.

CUSIP,trade time,yield convention,call schedule,tax status,curve,bid/ask; known terms and quotes only; no future corrections. Store observed_at, published_at, available_at, decision_at, source_id, immutable vintage, license class. Reject unknown or future availability; do not backfill corrections into earlier decisions.

Define schema from the specific data fields above; retain missingness and reason codes. Fit/train only on past windows; select hyperparameters on validation, then freeze holdout. For deterministic engines use synthetic boundary fixtures first. Compare advanced robust after-tax utility optimization only after initial model, with complexity ablation. Do not assume data exists because a public portal is available.

Modules: contracts.py validates fields; baseline.py implements comparator; model.py implements candidate; policy.py enforces eligibility and costs; evaluate.py produces net yield error, tracking risk, turnover; AMT/taxable munis and call fixtures. Reject tax rates heterogeneous; public trades not executable quotes. Track REQ-001..004 via TASKS. Rollback to baseline; no automatic deployment.
