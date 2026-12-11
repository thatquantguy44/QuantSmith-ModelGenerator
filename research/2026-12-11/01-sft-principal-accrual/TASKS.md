# TASKS — Settlement-Aware SFT Principal Accrual Reconstruction
All tasks BLOCKED pending implementation; evidence must be linked to close.
| Task | Work | Acceptance |
|---|---|---|
| T01 | Verify entitlement and schema for trade ID × settlement leg × day: signed cash, quantities, contractual accrual start/end basis, correction versions, rate and invoice | REQ-001, AC-001 |
| T02 | Implement clock fixture: At daily close use confirmed events and approved terms recorded before close; later correction produces a new version. | Reject future and duplicate records |
| T03 | Build Booked notional times daily rate | REQ-002, AC-002 independent reference |
| T04 | Implement Event-sourced decimal accrual ledger | REQ-003, AC-003 reproducible candidate |
| T05 | Stress Partial start, reversed payment, failed end leg, contractual trade-date exception; do not assume settled basis always applies. | Negative fixture and failure report |
| T06 | Evaluate Dollar MAE and exception precision; ≥25% lower adjudicated absolute error and 100% seeded principal errors detected. | REQ-004, AC-004 signed holdout evidence |
| T07 | Review access, costs and configuration hash | NFR-001, AC-005 |
Planned tests: test_sft_principal_accrual_asof, test_sft_principal_accrual_baseline, test_sft_principal_accrual_negative, test_sft_principal_accrual_holdout. None executed.
