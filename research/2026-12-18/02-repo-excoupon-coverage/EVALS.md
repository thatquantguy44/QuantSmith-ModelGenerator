# Evaluation — Repo Ex-Coupon Collateral Coverage Discontinuity
**QMG-20261218-02 | A — Securities finance | US/UK bonds | draft design, not implemented**

Null: no material improvement against feasible clean price or stale dirty mark. Candidate coupon-state coverage ledger; compare scenario bounds for delayed coupon receipts only with frozen validation.

Primary gate: Reduce false margin alerts 25% with zero seeded missed coverage deficits. Treat this as a proposed threshold; preregister before looking at holdout. Reject if threshold fails or any mandatory constraint is violated; inconclusive if insufficient observations.

Metrics and negative fixtures: false alerts, missed deficits and cent reconciliation; negative AI where allowed and double count fixtures. Stress coupon receipt/ownership and ex-date conventions differ. Temporal holdouts with embargo for overlapping targets, include failed/delisted entities when applicable, no future revisions; synthetic deterministic cases must pass all invariants. For predictive models report paired block-bootstrap intervals and multiple-testing adjustment; compare uncertainty and no-action. For deterministic models report fixture coverage and adjudicated false positives independently. Match costs, legal limits and opportunity sets. Illustrative only, not measured: 24-month project expenditure $120k (engineering, data, maintenance); annual operating benefit $110k net of incremental execution costs, assumed after 5 months. Driver: 1,100 investigations × $100 net annually. ROI=(B*(24-d)/12−C)/C=+45.1%; 50% benefit=-27.4%; zero benefit=−100%; break-even annual benefit $75.8k. No double counting; actual capacity/adoption/costs unverified.

Shadow gate: human review of source rights, exact implementation, out-of-sample performance and independent replication; no automatic action. No tests run.
