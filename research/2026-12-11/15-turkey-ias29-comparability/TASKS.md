# TASKS — Turkey IAS 29 Monetary Gain/Loss Comparability
All tasks BLOCKED pending implementation; evidence must be linked to close.
| Task | Work | Acceptance |
|---|---|---|
| T01 | Verify entitlement and schema for issuer × fiscal period × filing version: inflation indices, restated line items, monetary result, cash flow, functional currency | REQ-001, AC-001 |
| T02 | Implement clock fixture: After official filing and index release; prior vintages remain unchanged. | Reject future and duplicate records |
| T03 | Build Reported nominal/raw margin ranking | REQ-002, AC-002 independent reference |
| T04 | Implement Accounting normalization with reconciliation and abstention | REQ-003, AC-003 reproducible candidate |
| T05 | Stress Applying restatement twice, functional currency mismatch, IFRS changes; missing disclosed index or policy means block. | Negative fixture and failure report |
| T06 | Evaluate Reconciliation residual and cash-flow MAE; ≥98% extraction precision, ≥10% MAE improvement at ≥60% coverage. | REQ-004, AC-004 signed holdout evidence |
| T07 | Review access, costs and configuration hash | NFR-001, AC-005 |
Planned tests: test_turkey_ias29_comparability_asof, test_turkey_ias29_comparability_baseline, test_turkey_ias29_comparability_negative, test_turkey_ias29_comparability_holdout. None executed.
