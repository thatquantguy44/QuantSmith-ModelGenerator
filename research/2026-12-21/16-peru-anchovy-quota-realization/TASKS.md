# 16 — Peru Anchovy Quota Realization and Fishmeal Feed-Cost Risk

**B — Domestic/global quant | Peru fisheries / global aquaculture equities | Priority 92/100 | Proposal only**

## Traceable planned work (not started)
- T01 / REQ-01: archive public metadata and inventory season, region, quota_version, closure notice time, catch tonnes, yield, fishmeal price, importer exposure; obtain rights for Fishmeal spot/contracts and feed company consumption. Done when every field has unit/clock and access status; BLOCKED on rights.
- T02 / AC-01: construct as-of joins with Use original quota/closure announcements and released catches; no subsequent closure or final catch in features. Done when future/version mutation fixture is rejected.
- T03 / REQ-02: implement Announced quota × historical average yield; independent reference check and same universe. T04: implement Constrained cumulative catch state model; verify formula against hand-worked synthetic cases.
- T05 / AC-03: adversarial cases Quota change, juvenile closure, unit mismatch, missing catch not zero; assert invalid actions fail closed, no silent imputation.
- T06 / AC-02: evaluate Supply MAE, import-cost MAE, mass-balance violations; Closure-adjusted supply forecasts improve seasonal fishmeal import-cost MAE by 10% versus quota-only baseline. BLOCKED until authorized labels and holdout.
- T07 / AC-04: lock dependencies, manifest, cost audit and independent review. No deployment until approval.
