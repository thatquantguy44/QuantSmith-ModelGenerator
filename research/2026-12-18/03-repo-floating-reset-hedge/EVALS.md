# Evaluation — Floating Repo Reset Exposure Hedge
**QMG-20261218-03 | A — Securities finance | US dollar repo | draft design, not implemented**

Null: no material improvement against feasible static notional hedge. Candidate constrained least squares reset buckets; compare distributionally robust hedge with basis and margin scenarios only with frozen validation.

Primary gate: Reduce 20-day financing cash-flow RMSE 10% at same liquidity budget. Treat this as a proposed threshold; preregister before looking at holdout. Reject if threshold fails or any mandatory constraint is violated; inconclusive if insufficient observations.

Metrics and negative fixtures: cash-flow RMSE, ES95, margin; sign reversal and basis shocks. Stress benchmark not equivalent to book funding; hedge may worsen tail. Temporal holdouts with embargo for overlapping targets, include failed/delisted entities when applicable, no future revisions; synthetic deterministic cases must pass all invariants. For predictive models report paired block-bootstrap intervals and multiple-testing adjustment; compare uncertainty and no-action. For deterministic models report fixture coverage and adjudicated false positives independently. Match costs, legal limits and opportunity sets. Illustrative only, not measured: 24-month project expenditure $150k (engineering, data, maintenance); annual operating benefit $110k net of incremental execution costs, assumed after 6 months. Driver: $1bn eligible average funding × 1.1bp net annual risk-cost assumption. ROI=(B*(24-d)/12−C)/C=+10.0%; 50% benefit=-45.0%; zero benefit=−100%; break-even annual benefit $100.0k. No double counting; actual capacity/adoption/costs unverified.

Shadow gate: human review of source rights, exact implementation, out-of-sample performance and independent replication; no automatic action. No tests run.
