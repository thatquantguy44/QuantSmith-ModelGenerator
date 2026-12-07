# TASKS — B14 — China RMB Fixing Surprise and Offshore Hedge Basis
All implementation tasks BLOCKED/not started; require evidence, not generated completion claims.
| ID | Work | Acceptance |
|---|---|---|
| T1 | Obtain rights and versioned fields: official central parity, prior CNY close, basket currencies, CNH/CNY quotes, forward points, holidays | REQ-01 source/availability ledger approved |
| T2 | Construct synthetic negative fixture: holiday mismatch, inverted quote sign, revised expectation | AC-01 deterministic expected state |
| T3 | Build Prior-close basis and fixed hedge | AC-02 units, costs and identical opportunities |
| T4 | Implement Release-aligned residual + error-correction hedge, ablate Regime-switching state-space with robust hedge bounds | AC-03 holdout hedge RMSE, cost-adjusted tracking error, tail loss |
| T5 | Check Fixing formation may change and offshore/onshore access differs; no claim of intervention. and capacity | AC-04 report constraints, ROI assumptions, stress |
| T6 | Independent reviewer and security check | AC-05 reject future data/rights violations |
Proposed tests: test_cnh_cny_fixing_surprise_fixture, test_asof_reject, test_baseline_parity, test_gate, test_private_boundary. None implemented. Gate: ≥10% lower hedge RMSE and no worse 95% ES at same cost; no CNY access assumption
