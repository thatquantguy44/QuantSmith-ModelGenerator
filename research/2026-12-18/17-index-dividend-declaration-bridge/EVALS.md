# Evaluation — Index Dividend Futures Declaration-to-Settlement Bridge
**QMG-20261218-17 | B — Domestic/global quantitative research | US index derivatives | draft design, not implemented**

Null: no material improvement against feasible trailing seasonal dividend growth. Candidate declared point bridge plus issuer hazard; compare hierarchical suspension and hedge optimization only with frozen validation.

Primary gate: Reduce settlement forecast MAE 10% versus seasonal baseline, no increase in hedge ES. Treat this as a proposed threshold; preregister before looking at holdout. Reject if threshold fails or any mandatory constraint is violated; inconclusive if insufficient observations.

Metrics and negative fixtures: settlement MAE, hedge RMSE, ES; special dividend/rebalance. Stress membership and executable history licensing; declared dividends can change. Temporal holdouts with embargo for overlapping targets, include failed/delisted entities when applicable, no future revisions; synthetic deterministic cases must pass all invariants. For predictive models report paired block-bootstrap intervals and multiple-testing adjustment; compare uncertainty and no-action. For deterministic models report fixture coverage and adjudicated false positives independently. Match costs, legal limits and opportunity sets. Illustrative only, not measured: 24-month project expenditure $145k (engineering, data, maintenance); annual operating benefit $95k net of incremental execution costs, assumed after 7 months. Driver: $190m equivalent hypothetical exposure × 5bp net annual value, depth cap. ROI=(B*(24-d)/12−C)/C=-7.2%; 50% benefit=-53.6%; zero benefit=−100%; break-even annual benefit $102.4k. No double counting; actual capacity/adoption/costs unverified.

Shadow gate: human review of source rights, exact implementation, out-of-sample performance and independent replication; no automatic action. No tests run.
