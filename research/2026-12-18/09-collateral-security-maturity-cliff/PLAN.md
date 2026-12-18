# Implementation plan — Collateral Security Maturity Coverage Cliff
**QMG-20261218-09 | A — Securities finance | US Treasury collateral | draft design, not implemented**

**Pipeline:** source adapters → temporal schema → collateral-security-maturity-cliff features → replace on maturity day → time-expanded LP ladder → matched replay → evidence review.

CUSIP,maturity,coupon,lot,pledge,coverage,lead time; issue terms known before planning; no unsettled proceeds counted. Store observed_at, published_at, available_at, decision_at, source_id, immutable vintage, license class. Reject unknown or future availability; do not backfill corrections into earlier decisions.

Define schema from the specific data fields above; retain missingness and reason codes. Fit/train only on past windows; select hyperparameters on validation, then freeze holdout. For deterministic engines use synthetic boundary fixtures first. Compare advanced robust settlement lag and redemption cash scenarios only after initial model, with complexity ablation. Do not assume data exists because a public portal is available.

Modules: contracts.py validates fields; baseline.py implements comparator; model.py implements candidate; policy.py enforces eligibility and costs; evaluate.py produces shortfall ES, cost; holiday maturity and pending proceeds. Reject public Treasury stock not pledged inventory; contract rights differ. Track REQ-001..004 via TASKS. Rollback to baseline; no automatic deployment.
