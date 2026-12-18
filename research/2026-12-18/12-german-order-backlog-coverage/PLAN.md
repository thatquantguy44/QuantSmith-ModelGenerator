# Implementation plan — German Unfilled Order Coverage and Industrial Revenue
**QMG-20261218-12 | B — Domestic/global quantitative research | Germany/EU industrial equities | draft design, not implemented**

**Pipeline:** source adapters → temporal schema → german-order-backlog-coverage features → lagged orders and production → mixed-frequency distributed lag → matched replay → evidence review.

sector,month,release,backlog,turnover,orders,price adjustment,vintage; join release time to next session; prior issuer exposures. Store observed_at, published_at, available_at, decision_at, source_id, immutable vintage, license class. Reject unknown or future availability; do not backfill corrections into earlier decisions.

Define schema from the specific data fields above; retain missingness and reason codes. Fit/train only on past windows; select hyperparameters on validation, then freeze holdout. For deterministic engines use synthetic boundary fixtures first. Compare advanced state-space latent conversion residual only after initial model, with complexity ablation. Do not assume data exists because a public portal is available.

Modules: contracts.py validates fields; baseline.py implements comparator; model.py implements candidate; policy.py enforces eligibility and costs; evaluate.py produces MAE, sector holdout; incompatible units and future revisions. Reject indices not additive; residual is not observed cancellations. Track REQ-001..004 via TASKS. Rollback to baseline; no automatic deployment.
