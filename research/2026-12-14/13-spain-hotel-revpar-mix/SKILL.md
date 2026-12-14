---
name: spain-hotel-revpar-mix
description: "Research procedure for Spain Hotel Occupancy–Room-Rate Mix Earnings Nowcast"
---
# SKILL — Spain Hotel Occupancy–Room-Rate Mix Earnings Nowcast
B — Domestic/global quant | Spain and European hotel equities | ID 13
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

Trigger: Estimate local operating revenue and earnings sensitivity from fixed-mix hotel data.
1. Confirm hypothesis and authorized clock/fields: INE regional/category ADR, room occupancy/RevPAR, issuer location mix, financials; use vintage published monthly after release..
2. Register sources and units; build fixture zero occupancy, category reweighting with unchanged rates.
3. Calculate RevPAR=ADR×O; fixed weights w_r,c sum to 1; R*=Σw ADR·O; ADR=EUR/occupied room, O=room occupancy fraction (not bed occupancy); reconcile compatible series.
4. Reproduce national overnight stay growth; implement fixed-weight decomposition and distributed lag panel; ablate hierarchical region/category state-space with capacity changes.
5. Evaluate ≥10% lower revenue MAE; reconcile reported RevPAR where comparable; stress bed occupancy not room occupancy; changing portfolio mix; report negative/inconclusive results.
6. Produce manifest, claims, metrics and HANDOFF. If data absent, BLOCKED, not invented. Reusable units/temporal and evaluation modules; no executable skill currently installed.
