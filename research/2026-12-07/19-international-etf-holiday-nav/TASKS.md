# TASKS — B19 — International ETF Holiday Fair-Value Hedge Error
All implementation tasks BLOCKED/not started; require evidence, not generated completion claims.
| ID | Work | Acceptance |
|---|---|---|
| T1 | Obtain rights and versioned fields: ETF quotes, public holdings snapshots, official NAV methodology, local calendars/closes, FX and proxy futures | REQ-01 source/availability ledger approved |
| T2 | Construct synthetic negative fixture: US holiday/local market open, daylight saving, already fair-valued official NAV | AC-01 deterministic expected state |
| T3 | Build Local-close NAV and simple regional beta | AC-02 units, costs and identical opportunities |
| T4 | Implement Market-clock conditional fair-value interval, ablate Kalman latent value with asynchronous observations and robust hedge | AC-03 holdout next-open hedge RMSE, interval coverage, net spread cost |
| T5 | Check ETF portfolio may change and fair valuation vendor methodology is unknown. and capacity | AC-04 report constraints, ROI assumptions, stress |
| T6 | Independent reviewer and security check | AC-05 reject future data/rights violations |
Proposed tests: test_international_etf_holiday_nav_fixture, test_asof_reject, test_baseline_parity, test_gate, test_private_boundary. None implemented. Gate: ≥10% lower RMSE vs both baselines; report official fair-valued NAV separately; no arbitrage claim
