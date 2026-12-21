# 09 — Treasury Reopening Settlement Supply Shock to Specialness

**A — Securities finance | US Treasury repo | Priority 89/100 | Proposal only**

## Traceable planned work (not started)
- T01 / REQ-01: archive public metadata and inventory CUSIP, announcement/result/issue timestamps, offered/accepted par, outstanding float, GC and specific repo quote; obtain rights for CUSIP repo executable quotes and float reference. Done when every field has unit/clock and access status; BLOCKED on rights.
- T02 / AC-01: construct as-of joins with Future settlement calendar known at announcement; accepted amount only after result; settlement completion not assumed before issue. Done when future/version mutation fixture is rejected.
- T03 / REQ-02: implement Age/tenor fixed effects and trailing specialness; independent reference check and same universe. T04: implement Matched event panel with local projections; verify formula against hand-worked synthetic cases.
- T05 / AC-03: adversarial cases Anticipation, unscheduled reopening, simultaneous buybacks, no quote; assert invalid actions fail closed, no silent imputation.
- T06 / AC-02: evaluate MAE, pretrend/placebo, net spread after bid/ask and fees; A settlement-phase reopening model reduces five-day specialness MAE by 10% over age, tenor and lagged specialness alone. BLOCKED until authorized labels and holdout.
- T07 / AC-04: lock dependencies, manifest, cost audit and independent review. No deployment until approval.
