# TASKS — A05 — Beneficial-Owner Lending Mandate Effective-Date Drift
All implementation tasks BLOCKED/not started; require evidence, not generated completion claims.
| ID | Work | Acceptance |
|---|---|---|
| T1 | Obtain rights and versioned fields: mandate version, signed/received/effective timestamps, rule scope, grandfather flag, loan origination and status | REQ-01 source/availability ledger approved |
| T2 | Construct synthetic negative fixture: future-dated restriction with grandfathered legacy loan; ambiguous exception | AC-01 deterministic expected state |
| T3 | Build Latest mandate snapshot applied to all loans | AC-02 units, costs and identical opportunities |
| T4 | Implement Bitemporal rules and transition replay, ablate SMT counterexample generation and differential policy testing | AC-03 holdout seeded violation recall, false flags, rule provenance completeness |
| T5 | Check Text is not legal approval; missing grandfather clause means escalation. and capacity | AC-04 report constraints, ROI assumptions, stress |
| T6 | Independent reviewer and security check | AC-05 reject future data/rights violations |
Proposed tests: test_owner_mandate_effective_drift_fixture, test_asof_reject, test_baseline_parity, test_gate, test_private_boundary. None implemented. Gate: 100% seeded unauthorized cases detected; ≥25% fewer false flags; every decision cites rule version
