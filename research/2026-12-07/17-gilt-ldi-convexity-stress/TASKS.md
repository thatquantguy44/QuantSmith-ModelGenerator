# TASKS — B17 — UK Gilt LDI Nonlinear Duration-Liquidity Feedback
All implementation tasks BLOCKED/not started; require evidence, not generated completion claims.
| ID | Work | Acceptance |
|---|---|---|
| T1 | Obtain rights and versioned fields: nominal/real gilt curves, swap DV01 proxies, stress buffer scenarios, market depth and historical liquidity | REQ-01 source/availability ledger approved |
| T2 | Construct synthetic negative fixture: negative cash, illiquid sale cap, nonconvergent feedback | AC-01 deterministic expected state |
| T3 | Build Linear duration shock with fixed liquidity cost | AC-02 units, costs and identical opportunities |
| T4 | Implement Piecewise threshold feedback simulation, ablate Heterogeneous agent fixed point with endogenous market depth | AC-03 holdout tail exceedance calibration, stress yield error, sensitivity |
| T5 | Check Public curves do not reveal actual LDI leverage; microdata access required to validate causality. and capacity | AC-04 report constraints, ROI assumptions, stress |
| T6 | Independent reviewer and security check | AC-05 reject future data/rights violations |
Proposed tests: test_gilt_ldi_convexity_stress_fixture, test_asof_reject, test_baseline_parity, test_gate, test_private_boundary. None implemented. Gate: ≥10% lower holdout stress quantile loss; no calibration exclusively on 2022; bounded results under shocks
