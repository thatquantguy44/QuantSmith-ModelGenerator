# TASKS — A06 — Treasury Cash–Futures Cross-Margin Offset Decay
All implementation tasks BLOCKED/not started; require evidence, not generated completion claims.
| ID | Work | Acceptance |
|---|---|---|
| T1 | Obtain rights and versioned fields: positions, DV01, contract expiry, margin estimates by scenario, eligible account/version, liquidity buffers | REQ-01 source/availability ledger approved |
| T2 | Construct synthetic negative fixture: roll into new contract with different duration and offset revoked | AC-01 deterministic expected state |
| T3 | Build Static offset haircut and DV01 hedge | AC-02 units, costs and identical opportunities |
| T4 | Implement Scenario offset decay surface and constrained hedge, ablate Robust multi-period roll/hedge optimization | AC-03 holdout peak shortfall ES, margin prediction error, residual DV01 |
| T5 | Check Actual CCP algorithms/account approvals are not public; estimates cannot certify margin. and capacity | AC-04 report constraints, ROI assumptions, stress |
| T6 | Independent reviewer and security check | AC-05 reject future data/rights violations |
Proposed tests: test_cross_margin_offset_decay_fixture, test_asof_reject, test_baseline_parity, test_gate, test_private_boundary. None implemented. Gate: ≥10% lower peak shortfall ES with same DV01 tolerance and no eligibility violation
