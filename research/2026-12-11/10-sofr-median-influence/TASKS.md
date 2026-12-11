# TASKS — SOFR Volume-Median Influence and Clearing-Mix Sensitivity
All tasks BLOCKED pending implementation; evidence must be linked to close.
| Task | Work | Acceptance |
|---|---|---|
| T01 | Verify entitlement and schema for business day × rate percentile: published SOFR quantiles/volume; optional eligible transaction rates/weights | REQ-001, AC-001 |
| T02 | Implement clock fixture: After actual benchmark release; freeze vintage and model next release; no intraday assumption. | Reject future and duplicate records |
| T03 | Build Persistence and trailing median move | REQ-002, AC-002 independent reference |
| T04 | Implement Partial-identification bounds using published quantiles | REQ-003, AC-003 reproducible candidate |
| T05 | Stress Quantile interpolation not identified; compositional filtering, unknown G, benchmark revisions; compare wide honest bounds. | Negative fixture and failure report |
| T06 | Evaluate Interval coverage at least 90% for nominal 90% bands and ≥10% lower interval score vs baseline; no claim of exact influence with aggregates. | REQ-004, AC-004 signed holdout evidence |
| T07 | Review access, costs and configuration hash | NFR-001, AC-005 |
Planned tests: test_sofr_median_influence_asof, test_sofr_median_influence_baseline, test_sofr_median_influence_negative, test_sofr_median_influence_holdout. None executed.
