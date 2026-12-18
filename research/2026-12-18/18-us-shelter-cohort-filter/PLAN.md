# Implementation plan — US Continuing-Lease Shelter Inflation Cohort Filter
**QMG-20261218-18 | B — Domestic/global quantitative research | US inflation and rates | draft design, not implemented**

**Pipeline:** source adapters → temporal schema → us-shelter-cohort-filter features → AR(3) and raw new-rent proxy → nonnegative distributed lag → matched replay → evidence review.

reference month,first release,CPI rent/OER,proxy vintage; monthly decisions after release; freeze lag weights before holdout. Store observed_at, published_at, available_at, decision_at, source_id, immutable vintage, license class. Reject unknown or future availability; do not backfill corrections into earlier decisions.

Define schema from the specific data fields above; retain missingness and reason codes. Fit/train only on past windows; select hyperparameters on validation, then freeze holdout. For deterministic engines use synthetic boundary fixtures first. Compare advanced latent lease-reset state-space model only after initial model, with complexity ablation. Do not assume data exists because a public portal is available.

Modules: contracts.py validates fields; baseline.py implements comparator; model.py implements candidate; policy.py enforces eligibility and costs; evaluate.py produces six-month RMSE, coverage; release delay and regime breaks. Reject new renters not continuing renters; seasonal adjustment revisions. Track REQ-001..004 via TASKS. Rollback to baseline; no automatic deployment.
