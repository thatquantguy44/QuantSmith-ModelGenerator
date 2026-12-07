# TASKS — A08 — Prospective Loan Transparency and Fee Dispersion Study
All implementation tasks BLOCKED/not started; require evidence, not generated completion claims.
| ID | Work | Acceptance |
|---|---|---|
| T1 | Obtain rights and versioned fields: rule scope, actual dissemination timestamp, fee observations, term, security, volume and eligible participants | REQ-01 source/availability ledger approved |
| T2 | Construct synthetic negative fixture: placebo date, rule scope revision, no public feed, delayed publication | AC-01 deterministic expected state |
| T3 | Build Matched pre-event fee-dispersion panel | AC-02 units, costs and identical opportunities |
| T4 | Implement Prospective difference-in-differences with event-time effects, ablate Synthetic control and sensitivity to interference/anticipation | AC-03 holdout dispersion ratio, pre-trend test, coverage, participation |
| T5 | Check Policy timing may change; spillovers and vendor coverage changes invalidate controls. and capacity | AC-04 report constraints, ROI assumptions, stress |
| T6 | Independent reviewer and security check | AC-05 reject future data/rights violations |
Proposed tests: test_loan_transparency_event_study_fixture, test_asof_reject, test_baseline_parity, test_gate, test_private_boundary. None implemented. Gate: BLOCKED empirical until actual release and ≥6 months comparable pre/post history; then ≥10% decline and noninferior participation
