# 10 — Post-Maturity Pledge Release Latency and Reuse Readiness

**A — Securities finance | US collateral financing | Priority 88/100 | Proposal only**

## Traceable planned work (not started)
- T01 / REQ-01: archive public metadata and inventory lot_id, obligation_id, maturity_at, withdrawal_request_at, confirmation_at, restriction_status, balance; obtain rights for Custody SLA and market carry curves. Done when every field has unit/clock and access status; BLOCKED on rights.
- T02 / AC-01: construct as-of joins with Decision at maturity/request; only final confirmations unlock inventory; late amendments update state prospectively. Done when future/version mutation fixture is rejected.
- T03 / REQ-02: implement Assume maturity releases collateral; independent reference check and same universe. T04: implement Survival model plus hard availability state machine; verify formula against hand-worked synthetic cases.
- T05 / AC-03: adversarial cases Maturity without release, rejected withdrawal, collateral reuse rights unclear; assert invalid actions fail closed, no silent imputation.
- T06 / AC-02: evaluate Brier, false-ready rate, idle USD-hours, zero illegal allocations; Release-aware forecasts reduce false available inventory by 30% and weighted idle collateral value-hours by 10% at zero unauthorized allocations. BLOCKED until authorized labels and holdout.
- T07 / AC-04: lock dependencies, manifest, cost audit and independent review. No deployment until approval.
