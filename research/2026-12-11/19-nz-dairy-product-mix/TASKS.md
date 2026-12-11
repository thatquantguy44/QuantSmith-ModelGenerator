# TASKS — New Zealand Dairy Auction Product-Mix and NZD Risk
All tasks BLOCKED pending implementation; evidence must be linked to close.
| Task | Work | Acceptance |
|---|---|---|
| T01 | Verify entitlement and schema for auction event × product × delivery period: product price, supply/volume, timestamp, historical basket, FX | REQ-001, AC-001 |
| T02 | Implement clock fixture: At published event results, next executable market session; weights pre-event and never contemporaneous sold mix. | Reject future and duplicate records |
| T03 | Build Headline GDT index change + FX persistence | REQ-002, AC-002 independent reference |
| T04 | Implement Fixed-basket distributed lag | REQ-003, AC-003 reproducible candidate |
| T05 | Stress Selection of traded products, contract month changes, FX reaction before result access; no fill claim. | Negative fixture and failure report |
| T06 | Evaluate NZD volatility/revenue forecast MAE, net hedge cost; ≥10% improvement across held-out events. | REQ-004, AC-004 signed holdout evidence |
| T07 | Review access, costs and configuration hash | NFR-001, AC-005 |
Planned tests: test_nz_dairy_product_mix_asof, test_nz_dairy_product_mix_baseline, test_nz_dairy_product_mix_negative, test_nz_dairy_product_mix_holdout. None executed.
