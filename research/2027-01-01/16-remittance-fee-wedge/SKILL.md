# SKILL — Remittance fee wedge and recipient-currency cash receipts
B — Domestic/global quant | Emerging-market FX, Mexico/Central America | 16 | DESIGN ONLY — implementation/empirical validation BLOCKED.

---
name: remit-wedge-research
description: Research Remittance fee wedge and recipient-currency cash receipts with frozen input versions and explicit economic baseline.
---
1. Verify public source scope and rights: World Bank Remittance Prices Worldwide public catalog; licenses and restrictions differ.
2. Freeze corridor, survey_quote_date, release_ts, cost_component, flow, fx, fee_incidence; At actual quarterly survey publication; no latest fee backfill; flow release lag.
3. Manually solve one synthetic example using NetReceipt_{c,t}=Gross_{c,t}(1−κ_{c,v}) × FX_{c,t}; κ effective cost share from known corridor survey vintage, 0≤κ≤1; distinguish sender-paid from deducted fees, report scenario bounds. Forecast official comparable receipts only if definitions align.; include zero/missing and boundary cases.
4. Fit/replay Gross flows, seasonality and FX, then Corridor-weighted cost scenario regression; compare at identical capacity and friction.
5. Attack Survey quote not transaction; official flows may already net costs; route selection; stop or abstain rather than fill missing inputs.
6. Deliver reproducible manifest, evidence table, primary metric and negative results; gate 10% lower next-quarter comparable net-receipt forecast MAE; if target unavailable stop, no tradable FX claim.
