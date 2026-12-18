# Implementation plan — Floating Repo Reset Exposure Hedge
**QMG-20261218-03 | A — Securities finance | US dollar repo | draft design, not implemented**

**Pipeline:** source adapters → temporal schema → repo-floating-reset-hedge features → static notional hedge → constrained least squares reset buckets → matched replay → evidence review.

reset date, index, lag, notional, day count, futures/OIS bid/ask; only pre-decision quotes and first available fixings. Store observed_at, published_at, available_at, decision_at, source_id, immutable vintage, license class. Reject unknown or future availability; do not backfill corrections into earlier decisions.

Define schema from the specific data fields above; retain missingness and reason codes. Fit/train only on past windows; select hyperparameters on validation, then freeze holdout. For deterministic engines use synthetic boundary fixtures first. Compare advanced distributionally robust hedge with basis and margin scenarios only after initial model, with complexity ablation. Do not assume data exists because a public portal is available.

Modules: contracts.py validates fields; baseline.py implements comparator; model.py implements candidate; policy.py enforces eligibility and costs; evaluate.py produces cash-flow RMSE, ES95, margin; sign reversal and basis shocks. Reject benchmark not equivalent to book funding; hedge may worsen tail. Track REQ-001..004 via TASKS. Rollback to baseline; no automatic deployment.
