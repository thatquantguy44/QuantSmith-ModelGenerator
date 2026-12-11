# TASKS — Taiwan Semiconductor Electricity Tariff Pass-Through
All tasks BLOCKED pending implementation; evidence must be linked to close.
| Task | Work | Acceptance |
|---|---|---|
| T01 | Verify entitlement and schema for issuer × quarter × tariff class: public tariff notices, power consumption/disclosures, revenue, capacity utilization, FX | REQ-001, AC-001 |
| T02 | Implement clock fixture: After verified tariff announcement and relevant filing publication; treatment dates separate from implementation. | Reject future and duplicate records |
| T03 | Build Lagged margin + utilization + FX panel | REQ-002, AC-002 independent reference |
| T04 | Implement Exposure-weighted panel with tariff effective-date events | REQ-003, AC-003 reproducible candidate |
| T05 | Stress Tariff exposure and electricity intensity often undisclosed, contracts and energy hedges differ, customer price resets. | Negative fixture and failure report |
| T06 | Evaluate Margin MAE, out-of-issuer error; ≥10% improvement and sign stability; no causal claim absent parallel trends. | REQ-004, AC-004 signed holdout evidence |
| T07 | Review access, costs and configuration hash | NFR-001, AC-005 |
Planned tests: test_taiwan_chip_power_tariffs_asof, test_taiwan_chip_power_tariffs_baseline, test_taiwan_chip_power_tariffs_negative, test_taiwan_chip_power_tariffs_holdout. None executed.
