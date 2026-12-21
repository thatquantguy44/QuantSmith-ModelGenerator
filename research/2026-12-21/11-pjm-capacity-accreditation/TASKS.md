# 11 — PJM Capacity Accreditation and Generator Earnings Exposure

**B — Domestic/global quant | US power equities and credit | Priority 97/100 | Proposal only**

## Traceable planned work (not started)
- T01 / REQ-01: archive public metadata and inventory plant_id, zone, accreditation, delivery_year, auction price, commitment evidence, filing acceptance time; obtain rights for Plant-level accreditation, price histories and security returns. Done when every field has unit/clock and access status; BLOCKED on rights.
- T02 / AC-01: construct as-of joins with Freeze public preauction inputs Dec 21; Dec 22 after 4pm ET scheduled result excluded. Only apply to future delivery year, never current revenue. Done when future/version mutation fixture is rejected.
- T03 / REQ-02: implement Nameplate MW × zonal clearing price; independent reference check and same universe. T04: implement Accreditation-adjusted revenue bridge; verify formula against hand-worked synthetic cases.
- T05 / AC-03: adversarial cases Auction result leak, missing award, nameplate/accredited mix, double count contracts; assert invalid actions fail closed, no silent imputation.
- T06 / AC-02: evaluate Revenue MAE, interval coverage, mapping precision>=98%; Accredited-capacity scenarios improve next-year contracted capacity revenue MAE by 10% over nameplate MW × zonal price. BLOCKED until authorized labels and holdout.
- T07 / AC-04: lock dependencies, manifest, cost audit and independent review. No deployment until approval.
