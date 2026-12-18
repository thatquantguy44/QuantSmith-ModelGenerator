# Implementation plan — EU ETS Free Allocation Shortfall and Industrial Margin
**QMG-20261218-13 | B — Domestic/global quantitative research | EU industrial equities/credit | draft design, not implemented**

**Pipeline:** source adapters → temporal schema → eu-ets-allocation-shortfall features → gross emissions × carbon price → exposure intervals and panel → matched replay → evidence review.

installation,operator,parent vintage,verified emissions,allocation,publication date,price; freeze ownership and released amounts. Store observed_at, published_at, available_at, decision_at, source_id, immutable vintage, license class. Reject unknown or future availability; do not backfill corrections into earlier decisions.

Define schema from the specific data fields above; retain missingness and reason codes. Fit/train only on past windows; select hyperparameters on validation, then freeze holdout. For deterministic engines use synthetic boundary fixtures first. Compare advanced joint pass-through and stochastic production only after initial model, with complexity ablation. Do not assume data exists because a public portal is available.

Modules: contracts.py validates fields; baseline.py implements comparator; model.py implements candidate; policy.py enforces eligibility and costs; evaluate.py produces margin MAE, mapping precision, coverage; operator sale and delay. Reject registry not hedge or allowance bank data; no forced zero inventories. Track REQ-001..004 via TASKS. Rollback to baseline; no automatic deployment.
