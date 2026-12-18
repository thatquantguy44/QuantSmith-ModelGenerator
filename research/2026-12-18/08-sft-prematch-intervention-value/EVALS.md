# Evaluation — Pre-Match Settlement Exception Intervention Value
**QMG-20261218-08 | A — Securities finance | US/EU settlements | draft design, not implemented**

Null: no material improvement against feasible oldest unmatched first. Candidate randomized cost-weighted intervention study; compare doubly robust uplift + assignment only with frozen validation.

Primary gate: Improve timely resolutions per analyst hour 10% without missing mandatory cases. Treat this as a proposed threshold; preregister before looking at holdout. Reject if threshold fails or any mandatory constraint is violated; inconclusive if insufficient observations.

Metrics and negative fixtures: timely resolutions/hour, net cost; randomized holdout; mandatory and fairness fixtures. Stress selection bias; CTM source does not establish SFT coverage. Temporal holdouts with embargo for overlapping targets, include failed/delisted entities when applicable, no future revisions; synthetic deterministic cases must pass all invariants. For predictive models report paired block-bootstrap intervals and multiple-testing adjustment; compare uncertainty and no-action. For deterministic models report fixture coverage and adjudicated false positives independently. Match costs, legal limits and opportunity sets. Illustrative only, not measured: 24-month project expenditure $125k (engineering, data, maintenance); annual operating benefit $110k net of incremental execution costs, assumed after 5 months. Driver: 1,100 extra timely resolutions × $100 net annually. ROI=(B*(24-d)/12−C)/C=+39.3%; 50% benefit=-30.3%; zero benefit=−100%; break-even annual benefit $78.9k. No double counting; actual capacity/adoption/costs unverified.

Shadow gate: human review of source rights, exact implementation, out-of-sample performance and independent replication; no automatic action. No tests run.
