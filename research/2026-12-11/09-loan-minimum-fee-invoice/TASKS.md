# TASKS — Loan Minimum-Fee and Invoice Aggregation Assurance
All tasks BLOCKED pending implementation; evidence must be linked to close.
| Task | Work | Acceptance |
|---|---|---|
| T01 | Verify entitlement and schema for invoice group × contract × loan line: accruals, currency, group key, minimum fee, rounding convention, amendments | REQ-001, AC-001 |
| T02 | Implement clock fixture: At invoice generation using effective approved schedule known by cutoff. | Reject future and duplicate records |
| T03 | Build Round each line and sum | REQ-002, AC-002 independent reference |
| T04 | Implement Decimal contractual grouping evaluator | REQ-003, AC-003 reproducible candidate |
| T05 | Stress Minimum may not apply to credits, netting or all counterparties; missing schedule means abstain. | Negative fixture and failure report |
| T06 | Evaluate Adjustment dollar MAE, exact cent matches; ≥20% fewer verified errors and all seeded boundary cases caught. | REQ-004, AC-004 signed holdout evidence |
| T07 | Review access, costs and configuration hash | NFR-001, AC-005 |
Planned tests: test_loan_minimum_fee_invoice_asof, test_loan_minimum_fee_invoice_baseline, test_loan_minimum_fee_invoice_negative, test_loan_minimum_fee_invoice_holdout. None executed.
