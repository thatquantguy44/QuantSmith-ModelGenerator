# TASKS — Stock Split Loan Entitlement Quantity Reconciliation
All tasks BLOCKED pending implementation; evidence must be linked to close.
| Task | Work | Acceptance |
|---|---|---|
| T01 | Verify entitlement and schema for loan × event × allocation: official ratio numerator/denominator, effective date, receipt, entitlement, fractional disposition, corrections | REQ-001, AC-001 |
| T02 | Implement clock fixture: At event notice for provisional check; final reconciliation only when confirmed allocation available. | Reject future and duplicate records |
| T03 | Build Rounded post-split quantity check | REQ-002, AC-002 independent reference |
| T04 | Implement Rational-number entitlement ledger | REQ-003, AC-003 reproducible candidate |
| T05 | Stress Reverse split, fractional rules differ, late correction, special distributions; do not assume universal rounding. | Negative fixture and failure report |
| T06 | Evaluate 100% seeded mismatches, ≥25% fewer false escalations, zero duplicate claims. | REQ-004, AC-004 signed holdout evidence |
| T07 | Review access, costs and configuration hash | NFR-001, AC-005 |
Planned tests: test_loan_split_entitlement_asof, test_loan_split_entitlement_baseline, test_loan_split_entitlement_negative, test_loan_split_entitlement_holdout. None executed.
