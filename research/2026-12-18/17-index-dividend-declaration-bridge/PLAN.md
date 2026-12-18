# Implementation plan — Index Dividend Futures Declaration-to-Settlement Bridge
**QMG-20261218-17 | B — Domestic/global quantitative research | US index derivatives | draft design, not implemented**

**Pipeline:** source adapters → temporal schema → index-dividend-declaration-bridge features → trailing seasonal dividend growth → declared point bridge plus issuer hazard → matched replay → evidence review.

index members,divisor,declaration/ex-date,ordinary flag,contract calendar,quote; freeze announcement and membership as-of. Store observed_at, published_at, available_at, decision_at, source_id, immutable vintage, license class. Reject unknown or future availability; do not backfill corrections into earlier decisions.

Define schema from the specific data fields above; retain missingness and reason codes. Fit/train only on past windows; select hyperparameters on validation, then freeze holdout. For deterministic engines use synthetic boundary fixtures first. Compare advanced hierarchical suspension and hedge optimization only after initial model, with complexity ablation. Do not assume data exists because a public portal is available.

Modules: contracts.py validates fields; baseline.py implements comparator; model.py implements candidate; policy.py enforces eligibility and costs; evaluate.py produces settlement MAE, hedge RMSE, ES; special dividend/rebalance. Reject membership and executable history licensing; declared dividends can change. Track REQ-001..004 via TASKS. Rollback to baseline; no automatic deployment.
