# 15 — Korea Insurer K-ICS Transitional-Capital Dependence

**B — Domestic/global quant | Korean insurance equities and credit | Priority 93/100 | Proposal only**

## Traceable planned work (not started)
- T01 / REQ-01: archive public metadata and inventory insurer_id, available_capital, required_capital, relief type and amount, disclosure date, capital action; obtain rights for Insurer financial histories and credit prices. Done when every field has unit/clock and access status; BLOCKED on rights.
- T02 / AC-01: construct as-of joins with Use Dec 10 release for Sep-end ratios only after publication; approved transition schedule frozen by vintage. Done when future/version mutation fixture is rejected.
- T03 / REQ-02: implement Headline reported solvency ratio; independent reference check and same universe. T04: implement Bounded transition-adjusted logistic panel; verify formula against hand-worked synthetic cases.
- T05 / AC-03: adversarial cases Mix before/after relief, denominator zero, retroactive phase-out knowledge; assert invalid actions fail closed, no silent imputation.
- T06 / AC-02: evaluate Brier, interval coverage, capital-action recall; Transition-adjusted solvency features improve four-quarter capital-action Brier score by 10% versus headline K-ICS alone. BLOCKED until authorized labels and holdout.
- T07 / AC-04: lock dependencies, manifest, cost audit and independent review. No deployment until approval.
