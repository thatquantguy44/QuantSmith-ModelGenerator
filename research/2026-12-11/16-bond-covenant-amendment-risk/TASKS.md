# TASKS — US Corporate Bond Covenant Amendment Risk
All tasks BLOCKED pending implementation; evidence must be linked to close.
| Task | Work | Acceptance |
|---|---|---|
| T01 | Verify entitlement and schema for issuer × issue × indenture version: executed/amended documents, filing timestamps, approved clause taxonomy, credit events | REQ-001, AC-001 |
| T02 | Implement clock fixture: At filed amendment timestamp and independently approved mapping; future agreement or outcome excluded. | Reject future and duplicate records |
| T03 | Build Rating/leverage logistic | REQ-002, AC-002 independent reference |
| T04 | Implement Clause-difference extraction + hierarchical hazard | REQ-003, AC-003 reproducible candidate |
| T05 | Stress Amendments endogenous to distress; missing exhibits and applicability, legal uncertainty; avoid causal claim. | Negative fixture and failure report |
| T06 | Evaluate Brier, calibration, ≥98% clause evidence precision; ≥10% Brier gain and no unsupported clause classification. | REQ-004, AC-004 signed holdout evidence |
| T07 | Review access, costs and configuration hash | NFR-001, AC-005 |
Planned tests: test_bond_covenant_amendment_risk_asof, test_bond_covenant_amendment_risk_baseline, test_bond_covenant_amendment_risk_negative, test_bond_covenant_amendment_risk_holdout. None executed.
