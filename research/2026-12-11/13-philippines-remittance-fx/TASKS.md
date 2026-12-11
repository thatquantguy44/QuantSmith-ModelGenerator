# TASKS — Philippines Remittance Origin Mix and PHP Risk
All tasks BLOCKED pending implementation; evidence must be linked to close.
| Task | Work | Acceptance |
|---|---|---|
| T01 | Verify entitlement and schema for country/source × reference month: BSP USD remittances, published time, source exchange rates, local FX | REQ-001, AC-001 |
| T02 | Implement clock fixture: At observed public monthly release, forecast following 30 days; not the reference month. | Reject future and duplicate records |
| T03 | Build AR seasonal PHP volatility | REQ-002, AC-002 independent reference |
| T04 | Implement Origin-weighted distributed lag | REQ-003, AC-003 reproducible candidate |
| T05 | Stress Reported sending countries may be intermediary banks; USD denomination need not equal source currency; apply zero/missing handling. | Negative fixture and failure report |
| T06 | Evaluate Volatility MAE, calibration and FX hedge RMSE; ≥10% error reduction and stable sign on held-out regimes. | REQ-004, AC-004 signed holdout evidence |
| T07 | Review access, costs and configuration hash | NFR-001, AC-005 |
Planned tests: test_philippines_remittance_fx_asof, test_philippines_remittance_fx_baseline, test_philippines_remittance_fx_negative, test_philippines_remittance_fx_holdout. None executed.
