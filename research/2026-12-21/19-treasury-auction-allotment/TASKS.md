# 19 — Treasury Auction Bidder-Allotment Surprise and Curve Hedge

**B — Domestic/global quant | US rates | Priority 89/100 | Proposal only**

## Traceable planned work (not started)
- T01 / REQ-01: archive public metadata and inventory auction_id, tenor, offering, competitive category accepted amounts, result time, when-issued price, curve quotes; obtain rights for When-issued quotes and intraday executable yield curves. Done when every field has unit/clock and access status; BLOCKED on rights.
- T02 / AC-01: construct as-of joins with At official result dissemination; when-issued reference quote strictly pre-result; execute only next feasible quote. Done when future/version mutation fixture is rejected.
- T03 / REQ-02: implement Tail, bid-to-cover and lagged curve; independent reference check and same universe. T04: implement Composition residual ridge/local projection; verify formula against hand-worked synthetic cases.
- T05 / AC-03: adversarial cases Noncompetitive included in denominator, classification changes, result timestamp leak; assert invalid actions fail closed, no silent imputation.
- T06 / AC-02: evaluate RMSE, tail risk, transaction-cost-adjusted hedge error; Composition surprise improves next-session duration-neutral curve shock RMSE by 10% over auction tail and bid-to-cover alone. BLOCKED until authorized labels and holdout.
- T07 / AC-04: lock dependencies, manifest, cost audit and independent review. No deployment until approval.
