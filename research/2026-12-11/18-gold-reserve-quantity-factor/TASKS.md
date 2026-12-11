# TASKS — Official Gold Reserve Quantity versus Valuation Factor
All tasks BLOCKED pending implementation; evidence must be linked to close.
| Task | Work | Acceptance |
|---|---|---|
| T01 | Verify entitlement and schema for country × reserve reporting period: gold quantity/value, publication date, gold spot, real rates, coverage | REQ-001, AC-001 |
| T02 | Implement clock fixture: After each country's actual release; asynchronous countries not backfilled before publication. | Reject future and duplicate records |
| T03 | Build Real yield and USD monthly regression | REQ-002, AC-002 independent reference |
| T04 | Implement Quantity/valuation decomposition with lag-safe panel | REQ-003, AC-003 reproducible candidate |
| T05 | Stress Valuation methods differ, swaps and reclassification, missing official reporters; changes not necessarily market purchases. | Negative fixture and failure report |
| T06 | Evaluate Out-of-sample RMSE, calibration, net-cost simulation; ≥5% RMSE improvement; publication-delay placebo. | REQ-004, AC-004 signed holdout evidence |
| T07 | Review access, costs and configuration hash | NFR-001, AC-005 |
Planned tests: test_gold_reserve_quantity_factor_asof, test_gold_reserve_quantity_factor_baseline, test_gold_reserve_quantity_factor_negative, test_gold_reserve_quantity_factor_holdout. None executed.
