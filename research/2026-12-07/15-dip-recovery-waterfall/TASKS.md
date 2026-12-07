# TASKS — B15 — US Chapter 11 DIP Priority and Recovery Waterfall
All implementation tasks BLOCKED/not started; require evidence, not generated completion claims.
| ID | Work | Acceptance |
|---|---|---|
| T1 | Obtain rights and versioned fields: case docket, motion/order date, DIP amount/priority, claims, asset scenario, confirmed plan and distributions | REQ-01 source/availability ledger approved |
| T2 | Construct synthetic negative fixture: motion denied, same-rank pro rata, sealed document absent | AC-01 deterministic expected state |
| T3 | Build Leverage and industry median recovery | AC-02 units, costs and identical opportunities |
| T4 | Implement Evidence-extracted legal-priority waterfall and scenario bounds, ablate Bayesian asset value with disputed-claim scenarios and censored recovery | AC-03 holdout recovery MAE pp, interval coverage, extraction precision |
| T5 | Check RECAP coverage selection; recoveries delayed; legal interpretation requires specialist. and capacity | AC-04 report constraints, ROI assumptions, stress |
| T6 | Independent reviewer and security check | AC-05 reject future data/rights violations |
Proposed tests: test_dip_recovery_waterfall_fixture, test_asof_reject, test_baseline_parity, test_gate, test_private_boundary. None implemented. Gate: ≥10% lower MAE, ≥98% priority extraction precision on adjudicated sample; no inferred missing order
