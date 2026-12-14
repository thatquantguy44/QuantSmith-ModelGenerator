# PLAN — Spain Hotel Occupancy–Room-Rate Mix Earnings Nowcast
B — Domestic/global quant | Spain and European hotel equities | ID 13
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

## Architecture
Source adapter → immutable source/event ledger → as-of view → typed spain_hotel_revpar_mix features → baseline → candidate → paired holdout → economics and evidence review.
Inputs: INE regional/category ADR, room occupancy/RevPAR, issuer location mix, financials; use vintage published monthly after release.
Define exact field units and join keys before coding. Missingness is not zero; late corrections retained as new vintages. Public proxy does not establish granular access.
## Model choices
Baseline national overnight stay growth; candidate fixed-weight decomposition and distributed lag panel; advanced hierarchical region/category state-space with capacity changes. Compare same decision universe, costs and constraints. RevPAR=ADR×O; fixed weights w_r,c sum to 1; R*=Σw ADR·O; ADR=EUR/occupied room, O=room occupancy fraction (not bed occupancy); reconcile compatible series.
## Controls
Stress bed occupancy not room occupancy; changing portfolio mix. Fixture: zero occupancy, category reweighting with unchanged rates. REQ-01→T01/T02, REQ-02→T03, REQ-03→T04, REQ-04→T05, NFR→T02/T06. No live execution. medium/high for public monitoring.
