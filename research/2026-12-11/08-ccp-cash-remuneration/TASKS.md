# TASKS — CCP Cash-Margin Remuneration Opportunity Cost
All tasks BLOCKED pending implementation; evidence must be linked to close.
| Task | Work | Acceptance |
|---|---|---|
| T01 | Verify entitlement and schema for member × margin account × day: balances, credited rates, value dates, eligible securities, haircuts, treasury rates | REQ-001, AC-001 |
| T02 | Implement clock fixture: Before authorized daily collateral decision; only published terms and available balances; reconcile realized credits later. | Reject future and duplicate records |
| T03 | Build Fixed cash fraction | REQ-002, AC-002 independent reference |
| T04 | Implement Linear collateral carry optimization | REQ-003, AC-003 reproducible candidate |
| T05 | Stress Interest treatment varies by account/CCP; do not assume SOFR remuneration or access to all collateral. | Negative fixture and failure report |
| T06 | Evaluate Net carry, credit residual and coverage; ≥5% lower cost, zero coverage breaches. | REQ-004, AC-004 signed holdout evidence |
| T07 | Review access, costs and configuration hash | NFR-001, AC-005 |
Planned tests: test_ccp_cash_remuneration_asof, test_ccp_cash_remuneration_baseline, test_ccp_cash_remuneration_negative, test_ccp_cash_remuneration_holdout. None executed.
