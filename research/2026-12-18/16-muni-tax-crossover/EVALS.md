# Evaluation — Municipal Tax-Equivalent Crossover Curve
**QMG-20261218-16 | B — Domestic/global quantitative research | US munis/Treasuries | draft design, not implemented**

Null: no material improvement against feasible nominal muni/Treasury ratio. Candidate matched key-rate/call-adjusted curve; compare robust after-tax utility optimization only with frozen validation.

Primary gate: Reduce cost-adjusted relative-value forecast error 10% vs nominal ratio. Treat this as a proposed threshold; preregister before looking at holdout. Reject if threshold fails or any mandatory constraint is violated; inconclusive if insufficient observations.

Metrics and negative fixtures: net yield error, tracking risk, turnover; AMT/taxable munis and call fixtures. Stress tax rates heterogeneous; public trades not executable quotes. Temporal holdouts with embargo for overlapping targets, include failed/delisted entities when applicable, no future revisions; synthetic deterministic cases must pass all invariants. For predictive models report paired block-bootstrap intervals and multiple-testing adjustment; compare uncertainty and no-action. For deterministic models report fixture coverage and adjudicated false positives independently. Match costs, legal limits and opportunity sets. Illustrative only, not measured: 24-month project expenditure $135k (engineering, data, maintenance); annual operating benefit $85k net of incremental execution costs, assumed after 6 months. Driver: $170m eligible hypothetical exposure × 5bp annual net value. ROI=(B*(24-d)/12−C)/C=-5.6%; 50% benefit=-52.8%; zero benefit=−100%; break-even annual benefit $90.0k. No double counting; actual capacity/adoption/costs unverified.

Shadow gate: human review of source rights, exact implementation, out-of-sample performance and independent replication; no automatic action. No tests run.
