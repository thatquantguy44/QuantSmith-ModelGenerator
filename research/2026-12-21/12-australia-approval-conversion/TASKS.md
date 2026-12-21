# 12 — Australian Building Approval-to-Commencement Conversion and Supplier Demand

**B — Domestic/global quant | Australian equities and macro | Priority 96/100 | Proposal only**

## Traceable planned work (not started)
- T01 / REQ-01: archive public metadata and inventory region, building_type, approval_count, commencements, completion_count, release_version, issuer geography; obtain rights for Issuer segments, market returns and construction materials exposure. Done when every field has unit/clock and access status; BLOCKED on rights.
- T02 / AC-01: construct as-of joins with Monthly approvals and quarterly building activity only at first release; Sep-quarter activity scheduled Jan 13 2027 excluded. Done when future/version mutation fixture is rejected.
- T03 / REQ-02: implement Lagged approvals and prior starts; independent reference check and same universe. T04: implement Constrained distributed-lag cohort model; verify formula against hand-worked synthetic cases.
- T05 / AC-03: adversarial cases Revised approvals, inconsistent units, incomplete quarter, seasonal change; assert invalid actions fail closed, no silent imputation.
- T06 / AC-02: evaluate RMSE, MAE, cohort mass conservation; Cohort conversion model reduces next-two-quarter starts RMSE by 10% versus lagged approvals regression. BLOCKED until authorized labels and holdout.
- T07 / AC-04: lock dependencies, manifest, cost audit and independent review. No deployment until approval.
