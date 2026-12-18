# Evaluation — SOMA Small-Value Exercise Demand Decontamination
**QMG-20261218-04 | A — Securities finance | US Treasury lending | draft design, not implemented**

Null: no material improvement against feasible pool operations by date. Candidate tagged quantile forecast; compare hierarchical censored-demand model only with frozen validation.

Primary gate: Cut false scarcity alerts on exercises 20% and improve next-session pinball loss 5%. Treat this as a proposed threshold; preregister before looking at holdout. Reject if threshold fails or any mandatory constraint is violated; inconclusive if insufficient observations.

Metrics and negative fixtures: alert false-positive, pinball loss, tag precision 98%; same-day dual auctions and reschedule. Stress voluntary participants not whole market; public availability may be incomplete. Temporal holdouts with embargo for overlapping targets, include failed/delisted entities when applicable, no future revisions; synthetic deterministic cases must pass all invariants. For predictive models report paired block-bootstrap intervals and multiple-testing adjustment; compare uncertainty and no-action. For deterministic models report fixture coverage and adjudicated false positives independently. Match costs, legal limits and opportunity sets. Illustrative only, not measured: 24-month project expenditure $95k (engineering, data, maintenance); annual operating benefit $75k net of incremental execution costs, assumed after 4 months. Driver: 750 avoided alert reviews × $100 annually. ROI=(B*(24-d)/12−C)/C=+31.6%; 50% benefit=-34.2%; zero benefit=−100%; break-even annual benefit $57.0k. No double counting; actual capacity/adoption/costs unverified.

Shadow gate: human review of source rights, exact implementation, out-of-sample performance and independent replication; no automatic action. No tests run.
