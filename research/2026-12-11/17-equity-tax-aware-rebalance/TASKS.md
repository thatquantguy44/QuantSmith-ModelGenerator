# TASKS — Tax-Aware Multi-Account Equity Rebalancing Under Wash-Sale Constraints
All tasks BLOCKED pending implementation; evidence must be linked to close.
| Task | Work | Acceptance |
|---|---|---|
| T01 | Verify entitlement and schema for account × lot × daily trade: basis, holdings, purchases within review window, exposure mapping, tax assumptions | REQ-001, AC-001 |
| T02 | Implement clock fixture: Before proposed rebalance using approved current and prior trades; future purchases controlled by explicit policy, not known future prices. | Reject future and duplicate records |
| T03 | Build Periodic rebalance + separate loss harvesting | REQ-002, AC-002 independent reference |
| T04 | Implement Mixed-integer multi-account optimizer | REQ-003, AC-003 reproducible candidate |
| T05 | Stress Substantially identical classification legally uncertain; household/account scope incomplete; deferred tax not permanent alpha. | Negative fixture and failure report |
| T06 | Evaluate After-tax terminal liquidation value, tracking error, violations; ≥10% cost improvement and zero seeded prohibited cases. | REQ-004, AC-004 signed holdout evidence |
| T07 | Review access, costs and configuration hash | NFR-001, AC-005 |
Planned tests: test_equity_tax_aware_rebalance_asof, test_equity_tax_aware_rebalance_baseline, test_equity_tax_aware_rebalance_negative, test_equity_tax_aware_rebalance_holdout. None executed.
