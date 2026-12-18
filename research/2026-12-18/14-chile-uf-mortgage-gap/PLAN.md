# Implementation plan — Chile UF Mortgage Indexation Asset-Liability Gap
**QMG-20261218-14 | B — Domestic/global quantitative research | Chile bank credit and CLP rates | draft design, not implemented**

**Pipeline:** source adapters → temporal schema → chile-uf-mortgage-gap features → nominal rates and loan growth → indexation-aware distributed lag → matched replay → evidence review.

bank,quarter,UF asset/liability,announced daily path,NII,curve; use monthly schedule only after publication and filing as-of. Store observed_at, published_at, available_at, decision_at, source_id, immutable vintage, license class. Reject unknown or future availability; do not backfill corrections into earlier decisions.

Define schema from the specific data fields above; retain missingness and reason codes. Fit/train only on past windows; select hyperparameters on validation, then freeze holdout. For deterministic engines use synthetic boundary fixtures first. Compare advanced partial identification with derivatives bounds only after initial model, with complexity ablation. Do not assume data exists because a public portal is available.

Modules: contracts.py validates fields; baseline.py implements comparator; model.py implements candidate; policy.py enforces eligibility and costs; evaluate.py produces NII MAE and stress calibration; unpublished UF schedule test. Reject hedges, repricing and accounting detail may be missing. Track REQ-001..004 via TASKS. Rollback to baseline; no automatic deployment.
