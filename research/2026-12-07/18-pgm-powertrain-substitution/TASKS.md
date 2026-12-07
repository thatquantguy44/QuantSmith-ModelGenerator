# TASKS — B18 — South African PGM Powertrain-Mix Demand and Relative Margin
All implementation tasks BLOCKED/not started; require evidence, not generated completion claims.
| ID | Work | Acceptance |
|---|---|---|
| T1 | Obtain rights and versioned fields: IEA sales by powertrain, USGS supply, loadings ranges, producer volumes/cost, prices and FX | REQ-01 source/availability ledger approved |
| T2 | Construct synthetic negative fixture: EV projection misclassified as realized; zero tailpipe catalyst for BEV but other uses separate | AC-01 deterministic expected state |
| T3 | Build Aggregate car sales and trailing PGM prices | AC-02 units, costs and identical opportunities |
| T4 | Implement Physical demand accounting with scenario ranges, ablate Hierarchical substitution elasticity and producer margin model | AC-03 holdout margin MAE, demand interval coverage, sensitivity |
| T5 | Check Unknown catalyst loadings and recycled supply; metal prices endogenous. and capacity | AC-04 report constraints, ROI assumptions, stress |
| T6 | Independent reviewer and security check | AC-05 reject future data/rights violations |
Proposed tests: test_pgm_powertrain_substitution_fixture, test_asof_reject, test_baseline_parity, test_gate, test_private_boundary. None implemented. Gate: ≥10% lower margin MAE; rank stability across loading bounds; if not, publish scenario only
