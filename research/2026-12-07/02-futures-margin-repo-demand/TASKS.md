# TASKS — A02 — Treasury Futures Margin Shock to Repo Demand
All implementation tasks BLOCKED/not started; require evidence, not generated completion claims.
| ID | Work | Acceptance |
|---|---|---|
| T1 | Obtain rights and versioned fields: contract, signed category position, futures settlement price, multiplier, rate/volume vintage, issuance controls | REQ-01 source/availability ledger approved |
| T2 | Construct synthetic negative fixture: Tuesday position observed only Friday; futures roll must not create cash loss | AC-01 deterministic expected state |
| T3 | Build Historical repo volume and rate lags | AC-02 units, costs and identical opportunities |
| T4 | Implement Quantile regression using signed margin shock proxies, ablate State-space latent leverage with regime-dependent impulse responses | AC-03 holdout pinball loss, exceedance calibration, alert precision |
| T5 | Check COT categories do not identify basis trades; reverse causality and double counting. and capacity | AC-04 report constraints, ROI assumptions, stress |
| T6 | Independent reviewer and security check | AC-05 reject future data/rights violations |
Proposed tests: test_futures_margin_repo_demand_fixture, test_asof_reject, test_baseline_parity, test_gate, test_private_boundary. None implemented. Gate: ≥10% lower holdout 90th-percentile pinball loss at comparable coverage; robust excluding 2020
