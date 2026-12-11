# TASKS — US Earnings Guidance Interval Calibration
All tasks BLOCKED pending implementation; evidence must be linked to close.
| Task | Work | Acceptance |
|---|---|---|
| T01 | Verify entitlement and schema for issuer × metric × filing accession: guidance range, basis, fiscal period, release time, subsequent first reported outcome | REQ-001, AC-001 |
| T02 | Implement clock fixture: After first verified public guidance; corrections become new events; outcome never input. | Reject future and duplicate records |
| T03 | Build Unadjusted guidance endpoints with stated nominal calibration assumption | REQ-002, AC-002 independent reference |
| T04 | Implement Hierarchical conformal calibration stratified by metric and horizon | REQ-003, AC-003 reproducible candidate |
| T05 | Stress Non-GAAP definition changes, selective guidance and withdrawn guidance, fiscal periods; include delistings. | Negative fixture and failure report |
| T06 | Evaluate Interval score, empirical coverage, extraction precision ≥98%; ≥10% score improvement at ≥70% eligible coverage. | REQ-004, AC-004 signed holdout evidence |
| T07 | Review access, costs and configuration hash | NFR-001, AC-005 |
Planned tests: test_guidance_interval_calibration_asof, test_guidance_interval_calibration_baseline, test_guidance_interval_calibration_negative, test_guidance_interval_calibration_holdout. None executed.
