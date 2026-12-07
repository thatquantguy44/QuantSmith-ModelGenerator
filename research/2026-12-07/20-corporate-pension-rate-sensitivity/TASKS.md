# TASKS — B20 — US Corporate Defined-Benefit Pension Discount-Rate Exposure
All implementation tasks BLOCKED/not started; require evidence, not generated completion claims.
| ID | Work | Acceptance |
|---|---|---|
| T1 | Obtain rights and versioned fields: as-filed pension note assets/liabilities, discount rate, sensitivities, planned contributions, asset mix, yield/returns | REQ-01 source/availability ledger approved |
| T2 | Construct synthetic negative fixture: multiple plans, negative funded status, duration absent, non-US plan mix | AC-01 deterministic expected state |
| T3 | Build Funded ratio and trailing contributions | AC-02 units, costs and identical opportunities |
| T4 | Implement Disclosure-based duration/asset stress and panel forecast, ablate Hierarchical plan-level duration inference and stochastic cash-flow policy | AC-03 holdout contribution MAE USD scaled by assets, stress ranking, extraction accuracy |
| T5 | Check Discount-rate sensitivity disclosure incomplete; funding regulation and sponsor discretion confound. and capacity | AC-04 report constraints, ROI assumptions, stress |
| T6 | Independent reviewer and security check | AC-05 reject future data/rights violations |
Proposed tests: test_corporate_pension_rate_sensitivity_fixture, test_asof_reject, test_baseline_parity, test_gate, test_private_boundary. None implemented. Gate: ≥10% lower MAE and ≥98% verified numeric field precision; separate contributions from accounting expense
