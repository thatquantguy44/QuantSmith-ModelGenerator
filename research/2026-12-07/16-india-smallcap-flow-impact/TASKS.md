# TASKS — B16 — India Small-Cap Mutual Fund Flow Pressure and Exit Costs
All implementation tasks BLOCKED/not started; require evidence, not generated completion claims.
| ID | Work | Acceptance |
|---|---|---|
| T1 | Obtain rights and versioned fields: AMFI release category flows, fund-level flows/AUM, lagged disclosed holdings, ADV, quotes, fees | REQ-01 source/availability ledger approved |
| T2 | Construct synthetic negative fixture: flow release after month end; dissolved fund; stale holdings | AC-01 deterministic expected state |
| T3 | Build ADV/volatility-only liquidity risk | AC-02 units, costs and identical opportunities |
| T4 | Implement Flow-weighted pressure quantile panel, ablate Hierarchical fund redemption scenarios and nonlinear impact | AC-03 holdout pinball loss, tail alert recall, realized slippage |
| T5 | Check Flows react to returns; public aggregate insufficient for stock attribution. and capacity | AC-04 report constraints, ROI assumptions, stress |
| T6 | Independent reviewer and security check | AC-05 reject future data/rights violations |
Proposed tests: test_india_smallcap_flow_impact_fixture, test_asof_reject, test_baseline_parity, test_gate, test_private_boundary. None implemented. Gate: ≥10% lower pinball loss with matched alert rate; stable across excluded fund families
