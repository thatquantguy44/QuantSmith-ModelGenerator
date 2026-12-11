# TASKS — Securities-Lending Fee Currency Translation Attribution
All tasks BLOCKED pending implementation; evidence must be linked to close.
| Task | Work | Acceptance |
|---|---|---|
| T01 | Verify entitlement and schema for loan × currency × day: local accrual, reporting FX source, conversion policy, booking and corrections | REQ-001, AC-001 |
| T02 | Implement clock fixture: At daily reporting cut use only rates actually published/approved; later FX fixes create new snapshots. | Reject future and duplicate records |
| T03 | Build Compare USD revenue day-over-day | REQ-002, AC-002 independent reference |
| T04 | Implement Decimal exact decomposition with separately reported interaction | REQ-003, AC-003 reproducible candidate |
| T05 | Stress Inverse currency quote, mismatched timezone, rounded values, holiday carry; ECB reference is not a fill. | Negative fixture and failure report |
| T06 | Evaluate Residual dollars and exception precision; ≥90% residual reduction, exact synthetic identity to cent. | REQ-004, AC-004 signed holdout evidence |
| T07 | Review access, costs and configuration hash | NFR-001, AC-005 |
Planned tests: test_lending_fee_fx_attribution_asof, test_lending_fee_fx_attribution_baseline, test_lending_fee_fx_attribution_negative, test_lending_fee_fx_attribution_holdout. None executed.
