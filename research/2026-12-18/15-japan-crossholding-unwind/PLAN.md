# Implementation plan — Japanese Cross-Shareholding Unwind and Free-Float Supply
**QMG-20261218-15 | B — Domestic/global quantitative research | Japan equities | draft design, not implemented**

**Pipeline:** source adapters → temporal schema → japan-crossholding-unwind features → lagged turnover + announcement flag → bitemporal ownership graph panel → matched replay → evidence review.

issuer,holder,report,share count,classification,release,split; freeze ownership and listing universe at decision. Store observed_at, published_at, available_at, decision_at, source_id, immutable vintage, license class. Reject unknown or future availability; do not backfill corrections into earlier decisions.

Define schema from the specific data fields above; retain missingness and reason codes. Fit/train only on past windows; select hyperparameters on validation, then freeze holdout. For deterministic engines use synthetic boundary fixtures first. Compare advanced matched staggered event analysis with pretrends only after initial model, with complexity ablation. Do not assume data exists because a public portal is available.

Modules: contracts.py validates fields; baseline.py implements comparator; model.py implements candidate; policy.py enforces eligibility and costs; evaluate.py produces MAE, edge precision; merger/split/placebo. Reject transfer/reclassification not necessarily sale. Track REQ-001..004 via TASKS. Rollback to baseline; no automatic deployment.
