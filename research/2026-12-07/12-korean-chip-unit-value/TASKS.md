# TASKS — B12 — Korean Semiconductor Export Unit-Value versus Volume Cycle
All implementation tasks BLOCKED/not started; require evidence, not generated completion claims.
| ID | Work | Acceptance |
|---|---|---|
| T1 | Obtain rights and versioned fields: HS final code, value USD, quantity/unit, release revision, KRW, firm segment margins, historical mapping | REQ-01 source/availability ledger approved |
| T2 | Construct synthetic negative fixture: HS recode or kg versus units; initial and final vintages differ | AC-01 deterministic expected state |
| T3 | Build Lagged margins plus total semiconductor export growth | AC-02 units, costs and identical opportunities |
| T4 | Implement Fixed-basket index decomposition and MIDAS panel, ablate Hierarchical product-mix state-space and firm exposure model | AC-03 holdout margin MAE pp, direction accuracy, product coverage |
| T5 | Check Unit values are not transaction prices; quality changes and memory mix confound. and capacity | AC-04 report constraints, ROI assumptions, stress |
| T6 | Independent reviewer and security check | AC-05 reject future data/rights violations |
Proposed tests: test_korean_chip_unit_value_fixture, test_asof_reject, test_baseline_parity, test_gate, test_private_boundary. None implemented. Gate: ≥10% lower MAE and stable sign under unit/mix sensitivity; halt if quantity coverage insufficient
