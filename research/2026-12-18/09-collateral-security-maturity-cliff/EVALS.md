# Evaluation — Collateral Security Maturity Coverage Cliff
**QMG-20261218-09 | A — Securities finance | US Treasury collateral | draft design, not implemented**

Null: no material improvement against feasible replace on maturity day. Candidate time-expanded LP ladder; compare robust settlement lag and redemption cash scenarios only with frozen validation.

Primary gate: Reduce peak coverage-shortfall ES 10% without larger carrying budget. Treat this as a proposed threshold; preregister before looking at holdout. Reject if threshold fails or any mandatory constraint is violated; inconclusive if insufficient observations.

Metrics and negative fixtures: shortfall ES, cost; holiday maturity and pending proceeds. Stress public Treasury stock not pledged inventory; contract rights differ. Temporal holdouts with embargo for overlapping targets, include failed/delisted entities when applicable, no future revisions; synthetic deterministic cases must pass all invariants. For predictive models report paired block-bootstrap intervals and multiple-testing adjustment; compare uncertainty and no-action. For deterministic models report fixture coverage and adjudicated false positives independently. Match costs, legal limits and opportunity sets. Illustrative only, not measured: 24-month project expenditure $130k (engineering, data, maintenance); annual operating benefit $100k net of incremental execution costs, assumed after 6 months. Driver: $500m collateral × 2bp assumed net annual transfer/buffer cost reduction. ROI=(B*(24-d)/12−C)/C=+15.4%; 50% benefit=-42.3%; zero benefit=−100%; break-even annual benefit $86.7k. No double counting; actual capacity/adoption/costs unverified.

Shadow gate: human review of source rights, exact implementation, out-of-sample performance and independent replication; no automatic action. No tests run.
