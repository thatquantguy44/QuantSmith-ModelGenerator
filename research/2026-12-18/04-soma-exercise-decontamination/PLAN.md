# Implementation plan — SOMA Small-Value Exercise Demand Decontamination
**QMG-20261218-04 | A — Securities finance | US Treasury lending | draft design, not implemented**

**Pipeline:** source adapters → temporal schema → soma-exercise-decontamination features → pool operations by date → tagged quantile forecast → matched replay → evidence review.

operation_id,CUSIP,submission,acceptance,availability,type,announcement and result time; version amended dates; abstain on unknown type. Store observed_at, published_at, available_at, decision_at, source_id, immutable vintage, license class. Reject unknown or future availability; do not backfill corrections into earlier decisions.

Define schema from the specific data fields above; retain missingness and reason codes. Fit/train only on past windows; select hyperparameters on validation, then freeze holdout. For deterministic engines use synthetic boundary fixtures first. Compare advanced hierarchical censored-demand model only after initial model, with complexity ablation. Do not assume data exists because a public portal is available.

Modules: contracts.py validates fields; baseline.py implements comparator; model.py implements candidate; policy.py enforces eligibility and costs; evaluate.py produces alert false-positive, pinball loss, tag precision 98%; same-day dual auctions and reschedule. Reject voluntary participants not whole market; public availability may be incomplete. Track REQ-001..004 via TASKS. Rollback to baseline; no automatic deployment.
