# Evaluation — Securities Loan Indemnity Deductible Attachment
**QMG-20261218-07 | A — Securities finance | US agency lending | draft design, not implemented**

Null: no material improvement against feasible proportional notional cost. Candidate payout waterfall Monte Carlo; compare robust tail allocation with sparse-loss bounds only with frozen validation.

Primary gate: Improve stress-cost MAE 10% over proportional allocation and reproduce fixture payouts exactly. Treat this as a proposed threshold; preregister before looking at holdout. Reject if threshold fails or any mandatory constraint is violated; inconclusive if insufficient observations.

Metrics and negative fixtures: payout exactness, stress MAE; exclusions and exhausted aggregate limit. Stress deductibles are hypothetical contract terms, not universal market features. Temporal holdouts with embargo for overlapping targets, include failed/delisted entities when applicable, no future revisions; synthetic deterministic cases must pass all invariants. For predictive models report paired block-bootstrap intervals and multiple-testing adjustment; compare uncertainty and no-action. For deterministic models report fixture coverage and adjudicated false positives independently. Match costs, legal limits and opportunity sets. Illustrative only, not measured: 24-month project expenditure $155k (engineering, data, maintenance); annual operating benefit $90k net of incremental execution costs, assumed after 7 months. Driver: $300m hypothetical covered balance × 3bp avoided annual underpricing. ROI=(B*(24-d)/12−C)/C=-17.7%; 50% benefit=-58.9%; zero benefit=−100%; break-even annual benefit $109.4k. No double counting; actual capacity/adoption/costs unverified.

Shadow gate: human review of source rights, exact implementation, out-of-sample performance and independent replication; no automatic action. No tests run.
