# TASKS — EU Rail Entry and Airline Route Yield Substitution
All tasks BLOCKED pending implementation; evidence must be linked to close.
| Task | Work | Acceptance |
|---|---|---|
| T01 | Verify entitlement and schema for corridor × month: actual service entry, journey time, passenger counts, historical fares/capacity, fuel, operator exposures | REQ-001, AC-001 |
| T02 | Implement clock fixture: At confirmed public entry or timetable publication for prospective forecasting; use as-known dates and releases. | Reject future and duplicate records |
| T03 | Build Seasonal route demand/fuel regression | REQ-002, AC-002 independent reference |
| T04 | Implement Staggered cohort event study and exposure-weighted panel | REQ-003, AC-003 reproducible candidate |
| T05 | Stress Rail service endogenous to demand, pandemic breaks, fare datasets and itinerary mix incomplete; public annual report lagged. | Negative fixture and failure report |
| T06 | Evaluate Yield MAE, pretrend/placebo checks, ≥10% MAE improvement; no causal claim if identification fails. | REQ-004, AC-004 signed holdout evidence |
| T07 | Review access, costs and configuration hash | NFR-001, AC-005 |
Planned tests: test_eu_rail_airline_yield_asof, test_eu_rail_airline_yield_baseline, test_eu_rail_airline_yield_negative, test_eu_rail_airline_yield_holdout. None executed.
