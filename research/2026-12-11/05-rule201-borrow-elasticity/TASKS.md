# TASKS — Rule 201 Trigger and Stock-Loan Demand Elasticity
All tasks BLOCKED pending implementation; evidence must be linked to close.
| Task | Work | Acceptance |
|---|---|---|
| T01 | Verify entitlement and schema for security × timestamp: official restriction activation, quote/trade history, locates, security master incl delistings | REQ-001, AC-001 |
| T02 | Implement clock fixture: At verified trigger timestamp or next open; never use final intraday low to decide earlier. | Reject future and duplicate records |
| T03 | Build Return/volume Poisson count model | REQ-002, AC-002 independent reference |
| T04 | Implement Threshold-local event panel with matching | REQ-003, AC-003 reproducible candidate |
| T05 | Stress Price crossing endogenous; repeated triggers, halts, exceptions and close-to-close misclassification. | Negative fixture and failure report |
| T06 | Evaluate Count deviance, fill noninferiority; ≥10% lower deviance, density/balance and placebo checks; otherwise predictive only. | REQ-004, AC-004 signed holdout evidence |
| T07 | Review access, costs and configuration hash | NFR-001, AC-005 |
Planned tests: test_rule201_borrow_elasticity_asof, test_rule201_borrow_elasticity_baseline, test_rule201_borrow_elasticity_negative, test_rule201_borrow_elasticity_holdout. None executed.
