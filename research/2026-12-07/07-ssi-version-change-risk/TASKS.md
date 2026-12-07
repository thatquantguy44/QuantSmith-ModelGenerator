# TASKS — A07 — Standing Settlement Instruction Version-Change Risk Gate
All implementation tasks BLOCKED/not started; require evidence, not generated completion claims.
| ID | Work | Acceptance |
|---|---|---|
| T1 | Obtain rights and versioned fields: synthetic SSI key, market, account token, version, effective/received time, approval proof, settlement release status | REQ-01 source/availability ledger approved |
| T2 | Construct synthetic negative fixture: stale authenticated instruction, duplicate change, missing second approval | AC-01 deterministic expected state |
| T3 | Build Latest SSI lookup plus manual comparison | AC-02 units, costs and identical opportunities |
| T4 | Implement Bitemporal field diff and approval state machine, ablate Graph consistency and calibrated anomaly triage | AC-03 holdout seeded recall, benign false escalations, review latency |
| T5 | Check Never expose account identifiers or assume anomaly score establishes fraud. and capacity | AC-04 report constraints, ROI assumptions, stress |
| T6 | Independent reviewer and security check | AC-05 reject future data/rights violations |
Proposed tests: test_ssi_version_change_risk_fixture, test_asof_reject, test_baseline_parity, test_gate, test_private_boundary. None implemented. Gate: 100% seeded unapproved changes blocked in fixtures; ≥25% fewer benign escalations; no release action
