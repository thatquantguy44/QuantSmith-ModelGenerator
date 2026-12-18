# Implementation plan — Stock Compensation Net Dilution versus Buyback Offset
**QMG-20261218-11 | B — Domestic/global quantitative research | US equities | draft design, not implemented**

**Pipeline:** source adapters → temporal schema → sbc-buyback-net-dilution features → buyback yield and lagged share growth → accession-aware share bridge + panel regression → matched replay → evidence review.

issuer,accession,period,end shares,repurchased shares,award settlement,split factor; accepted filing before next-session decision, preserve restatements. Store observed_at, published_at, available_at, decision_at, source_id, immutable vintage, license class. Reject unknown or future availability; do not backfill corrections into earlier decisions.

Define schema from the specific data fields above; retain missingness and reason codes. Fit/train only on past windows; select hyperparameters on validation, then freeze holdout. For deterministic engines use synthetic boundary fixtures first. Compare advanced interval issuance residual and delisted-issuer panel only after initial model, with complexity ablation. Do not assume data exists because a public portal is available.

Modules: contracts.py validates fields; baseline.py implements comparator; model.py implements candidate; policy.py enforces eligibility and costs; evaluate.py produces MAE, residual, evidence precision 98%; split and treasury retirement. Reject SBC expense not shares; weighted-average versus endpoint distinction. Track REQ-001..004 via TASKS. Rollback to baseline; no automatic deployment.
