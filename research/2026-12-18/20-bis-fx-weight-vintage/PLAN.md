# Implementation plan — BIS Effective FX Weight Vintage Import-Cost Exposure
**QMG-20261218-20 | B — Domestic/global quantitative research | Multi-country including EM | draft design, not implemented**

**Pipeline:** source adapters → temporal schema → bis-fx-weight-vintage features → published NEER + AR → frozen-weight panel distributed lag → matched replay → evidence review.

country,partner,weight vintage/release,FX,producer price release; prohibit weights based on future trade years; country holdout. Store observed_at, published_at, available_at, decision_at, source_id, immutable vintage, license class. Reject unknown or future availability; do not backfill corrections into earlier decisions.

Define schema from the specific data fields above; retain missingness and reason codes. Fit/train only on past windows; select hyperparameters on validation, then freeze holdout. For deterministic engines use synthetic boundary fixtures first. Compare advanced hierarchical time-varying pass-through with weight uncertainty only after initial model, with complexity ablation. Do not assume data exists because a public portal is available.

Modules: contracts.py validates fields; baseline.py implements comparator; model.py implements candidate; policy.py enforces eligibility and costs; evaluate.py produces RMSE, sign stability, country holdout; future weight and inverted FX tests. Reject BIS weights reflect competition not importer-specific exposure; archived weights may be missing. Track REQ-001..004 via TASKS. Rollback to baseline; no automatic deployment.
