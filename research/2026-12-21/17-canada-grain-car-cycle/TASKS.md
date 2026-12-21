# 17 — Canadian Grain Rail Car-Cycle Congestion and Prairie Basis

**B — Domestic/global quant | Canada grain / rail equities | Priority 91/100 | Proposal only**

## Traceable planned work (not started)
- T01 / REQ-01: archive public metadata and inventory crop_week, reported car cycles, cars in service or proxy, load factor, shipments, stocks, regional cash prices; obtain rights for Licensed cash bids, futures, freight and car data. Done when every field has unit/clock and access status; BLOCKED on rights.
- T02 / AC-01: construct as-of joins with Use published weekly/monthly reports; Dec 16 week 18 release is eligible; never interpolate unpublished weeks backward. Done when future/version mutation fixture is rejected.
- T03 / REQ-02: implement Seasonal basis and regional inventory model; independent reference check and same universe. T04: implement Physical throughput proxy and error correction; verify formula against hand-worked synthetic cases.
- T05 / AC-03: adversarial cases Weather disruption, double-counted cars, cycle zero, crop-year rollover; assert invalid actions fail closed, no silent imputation.
- T06 / AC-02: evaluate MAE, directional basis error, regime robustness, net hedge costs; Car-cycle-derived throughput pressure improves next-month prairie cash-to-futures basis MAE by 10% versus inventory/seasonality. BLOCKED until authorized labels and holdout.
- T07 / AC-04: lock dependencies, manifest, cost audit and independent review. No deployment until approval.
