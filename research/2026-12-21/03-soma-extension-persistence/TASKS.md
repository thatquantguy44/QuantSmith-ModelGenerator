# 03 — SOMA Loan Extension Persistence and Scarcity Duration

**A — Securities finance | US Treasury securities lending | Priority 95/100 | Proposal only**

## Traceable planned work (not started)
- T01 / REQ-01: archive public metadata and inventory CUSIP, operation_type, accepted_par, extension_par, extension_fee, released_at, GC/specific repo rate; obtain rights for CUSIP specific repo quotes. Done when every field has unit/clock and access status; BLOCKED on rights.
- T02 / AC-01: construct as-of joins with Only after operation results disseminate; exclude exercises and use licensed quotes timestamped before prediction; later labels withheld. Done when future/version mutation fixture is rejected.
- T03 / REQ-02: implement Lagged specialness and ordinary auction demand; independent reference check and same universe. T04: implement Panel quantile regression with extension share; verify formula against hand-worked synthetic cases.
- T05 / AC-03: adversarial cases Exercise mixed into extensions, zero amounts, missing quotes not zero; assert invalid actions fail closed, no silent imputation.
- T06 / AC-02: evaluate Pinball loss at 0.9, calibration, stable issue holdout; Extension-aware features reduce next-five-business-day issue scarcity forecast pinball loss by 10% over auction-only signals. BLOCKED until authorized labels and holdout.
- T07 / AC-04: lock dependencies, manifest, cost audit and independent review. No deployment until approval.
