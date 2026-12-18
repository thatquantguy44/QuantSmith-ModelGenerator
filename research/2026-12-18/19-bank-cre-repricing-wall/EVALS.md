# Evaluation — US Bank CRE Repricing versus Maturity Wall
**QMG-20261218-19 | B — Domestic/global quantitative research | US regional bank credit | draft design, not implemented**

Null: no material improvement against feasible CRE/assets and historic delinquency. Candidate interval stress features + logistic panel; compare hierarchical competing-risk refinancing only with frozen validation.

Primary gate: Improve four-quarter CRE delinquency Brier score 10% versus concentration/lagged delinquency. Treat this as a proposed threshold; preregister before looking at holdout. Reject if threshold fails or any mandatory constraint is violated; inconclusive if insufficient observations.

Metrics and negative fixtures: Brier, calibration, tail recall; missing maturities and failed banks. Stress aggregate Call Reports lack loan terms/NOI; do not infer exact maturity. Temporal holdouts with embargo for overlapping targets, include failed/delisted entities when applicable, no future revisions; synthetic deterministic cases must pass all invariants. For predictive models report paired block-bootstrap intervals and multiple-testing adjustment; compare uncertainty and no-action. For deterministic models report fixture coverage and adjudicated false positives independently. Match costs, legal limits and opportunity sets. Illustrative only, not measured: 24-month project expenditure $150k (engineering, data, maintenance); annual operating benefit $95k net of incremental execution costs, assumed after 7 months. Driver: $190m hypothetical bank exposure × 5bp assumed annual risk value. ROI=(B*(24-d)/12−C)/C=-10.3%; 50% benefit=-55.1%; zero benefit=−100%; break-even annual benefit $105.9k. No double counting; actual capacity/adoption/costs unverified.

Shadow gate: human review of source rights, exact implementation, out-of-sample performance and independent replication; no automatic action. No tests run.
