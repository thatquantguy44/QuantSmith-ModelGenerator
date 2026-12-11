# TASKS — Lendable Tax-Lot Sale Conflict Allocator
All tasks BLOCKED pending implementation; evidence must be linked to close.
| Task | Work | Acceptance |
|---|---|---|
| T01 | Verify entitlement and schema for account × lot × security: cost basis, holding period, on-loan quantity, availability, sale instruction, approved tax policy | REQ-001, AC-001 |
| T02 | Implement clock fixture: At approved sale instruction; use only predecision lot and loan states; no future gains or final recall confirmation. | Reject future and duplicate records |
| T03 | Build Highest eligible basis lot first | REQ-002, AC-002 independent reference |
| T04 | Implement Mixed-integer cost-aware lot selector | REQ-003, AC-003 reproducible candidate |
| T05 | Stress Wash-sale interaction, unobserved other accounts, fungible securities versus bookkeeping lot assignment; no automatic tax certification. | Negative fixture and failure report |
| T06 | Evaluate Net modeled cost, settlement misses, tax-rule violations; ≥5% reduction and zero seeded eligibility breaches. | REQ-004, AC-004 signed holdout evidence |
| T07 | Review access, costs and configuration hash | NFR-001, AC-005 |
Planned tests: test_loan_taxlot_sale_conflict_asof, test_loan_taxlot_sale_conflict_baseline, test_loan_taxlot_sale_conflict_negative, test_loan_taxlot_sale_conflict_holdout. None executed.
