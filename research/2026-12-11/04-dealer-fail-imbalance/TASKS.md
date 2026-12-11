# TASKS — Primary-Dealer Receive/Deliver Fail Imbalance Monitor
All tasks BLOCKED pending implementation; evidence must be linked to close.
| Task | Work | Acceptance |
|---|---|---|
| T01 | Verify entitlement and schema for week × asset category: cumulative receive/deliver fails, financing volume, release date and revisions | REQ-001, AC-001 |
| T02 | Implement clock fixture: First public release after reporting week; forecast next not-yet-published week. | Reject future and duplicate records |
| T03 | Build Trailing gross fails quantile | REQ-002, AC-002 independent reference |
| T04 | Implement Quantile regression with lagged normalized imbalance | REQ-003, AC-003 reproducible candidate |
| T05 | Stress Fails include outright trades; no inferred dealer identity or causal direction; test category breaks and zero totals. | Negative fixture and failure report |
| T06 | Evaluate Pinball loss, alert precision; ≥10% improvement at same false alert rate. | REQ-004, AC-004 signed holdout evidence |
| T07 | Review access, costs and configuration hash | NFR-001, AC-005 |
Planned tests: test_dealer_fail_imbalance_asof, test_dealer_fail_imbalance_baseline, test_dealer_fail_imbalance_negative, test_dealer_fail_imbalance_holdout. None executed.
