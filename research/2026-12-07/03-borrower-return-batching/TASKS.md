# TASKS — A03 — Borrower-Initiated Return Batch Timing and Relending
All implementation tasks BLOCKED/not started; require evidence, not generated completion claims.
| ID | Work | Acceptance |
|---|---|---|
| T1 | Obtain rights and versioned fields: loan_id, return_notice_time, actual_settlement_time, security, shares, relending demand, cutoffs | REQ-01 source/availability ledger approved |
| T2 | Construct synthetic negative fixture: late partial return and cancellation after notice; censored loan still open | AC-01 deterministic expected state |
| T3 | Build Fixed expected return lag plus settled-only FIFO | AC-02 units, costs and identical opportunities |
| T4 | Implement Competing-risk return completion survival and time-window assignment, ablate Semi-Markov discrete event simulation with demand scenarios | AC-03 holdout idle-share-hours, settlement SLA, net fee, failed deliveries |
| T5 | Check Borrower return notices not guaranteed; competing recalls and endogenous demand. and capacity | AC-04 report constraints, ROI assumptions, stress |
| T6 | Independent reviewer and security check | AC-05 reject future data/rights violations |
Proposed tests: test_borrower_return_batching_fixture, test_asof_reject, test_baseline_parity, test_gate, test_private_boundary. None implemented. Gate: ≥10% fewer idle-share-hours and no incremental failed delivery on matched replay
