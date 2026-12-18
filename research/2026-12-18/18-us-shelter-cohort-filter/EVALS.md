# Evaluation — US Continuing-Lease Shelter Inflation Cohort Filter
**QMG-20261218-18 | B — Domestic/global quantitative research | US inflation and rates | draft design, not implemented**

Null: no material improvement against feasible AR(3) and raw new-rent proxy. Candidate nonnegative distributed lag; compare latent lease-reset state-space model only with frozen validation.

Primary gate: Reduce six-month shelter forecast RMSE 10% versus AR and raw new-rent proxy. Treat this as a proposed threshold; preregister before looking at holdout. Reject if threshold fails or any mandatory constraint is violated; inconclusive if insufficient observations.

Metrics and negative fixtures: six-month RMSE, coverage; release delay and regime breaks. Stress new renters not continuing renters; seasonal adjustment revisions. Temporal holdouts with embargo for overlapping targets, include failed/delisted entities when applicable, no future revisions; synthetic deterministic cases must pass all invariants. For predictive models report paired block-bootstrap intervals and multiple-testing adjustment; compare uncertainty and no-action. For deterministic models report fixture coverage and adjudicated false positives independently. Match costs, legal limits and opportunity sets. Illustrative only, not measured: 24-month project expenditure $115k (engineering, data, maintenance); annual operating benefit $80k net of incremental execution costs, assumed after 5 months. Driver: $160m duration-sensitive hypothetical assets × 5bp annual decision value. ROI=(B*(24-d)/12−C)/C=+10.1%; 50% benefit=-44.9%; zero benefit=−100%; break-even annual benefit $72.6k. No double counting; actual capacity/adoption/costs unverified.

Shadow gate: human review of source rights, exact implementation, out-of-sample performance and independent replication; no automatic action. No tests run.
