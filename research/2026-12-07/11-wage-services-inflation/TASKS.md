# TASKS — B11 — Euro-Area Signed Wage Agreement Coverage and Services Inflation
All implementation tasks BLOCKED/not started; require evidence, not generated completion claims.
| ID | Work | Acceptance |
|---|---|---|
| T1 | Obtain rights and versioned fields: wage tracker release vintage, coverage, smoothed/unsmoothed wages, HICP flash/final, productivity, country | REQ-01 source/availability ledger approved |
| T2 | Construct synthetic negative fixture: later agreement backfilled into old vintage; low coverage at far horizon | AC-01 deterministic expected state |
| T3 | Build AR services inflation plus lagged wages | AC-02 units, costs and identical opportunities |
| T4 | Implement Coverage-weighted hierarchical distributed lag, ablate Measurement-error state-space model with partial pooling | AC-03 holdout MAE pp, interval coverage, country holdout stability |
| T5 | Check Coverage endogeneity, overlapping wage horizons and energy/tax effects. and capacity | AC-04 report constraints, ROI assumptions, stress |
| T6 | Independent reviewer and security check | AC-05 reject future data/rights violations |
Proposed tests: test_wage_services_inflation_fixture, test_asof_reject, test_baseline_parity, test_gate, test_private_boundary. None implemented. Gate: ≥10% lower MAE vs both baselines; ≥80% empirical coverage for 90% interval; no one-country dependence
