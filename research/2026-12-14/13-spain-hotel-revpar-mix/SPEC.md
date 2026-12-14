# SPEC — Spain Hotel Occupancy–Room-Rate Mix Earnings Nowcast
B — Domestic/global quant | Spain and European hotel equities | ID 13
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

## Decision and H1
Aggregate tourism growth confounds occupancy, room price and changing hotel category mix. Estimate local operating revenue and earnings sensitivity from fixed-mix hotel data. Fixed-mix occupancy and ADR components improve quarterly revenue forecast MAE 10% over tourist-night growth.
H0: no material improvement against national overnight stay growth at equal feasible cost/risk.
## Formulation
`RevPAR=ADR×O; fixed weights w_r,c sum to 1; R*=Σw ADR·O; ADR=EUR/occupied room, O=room occupancy fraction (not bed occupancy); reconcile compatible series.`
## Data contract
INE regional/category ADR, room occupancy/RevPAR, issuer location mix, financials; use vintage published monthly after release. Required metadata: source_id, entity/instrument ID, effective_at, published_at, received_at, available_at=max(publication, authorized receipt), vintage_id, unit, license. Unknown time => quarantine.
## Requirements
- REQ-01 reconstruct decision-time states from specified input.
- REQ-02 implement national overnight stay growth with feasible costs.
- REQ-03 implement fixed-weight decomposition and distributed lag panel and compare hierarchical region/category state-space with capacity changes only after baseline.
- REQ-04 evaluate ≥10% lower revenue MAE; reconcile reported RevPAR where comparable.
- NFR-01 deterministic replay, versioned units, no future joins.
- NFR-02 no unauthorized data/actions; abstain on invalid permissions.
## Acceptance
AC-01 fixture zero occupancy, category reweighting with unchanged rates rejected or handled as specified; AC-02 comparator independently reproduces economics; AC-03 heldout gate ≥10% lower revenue MAE; reconcile reported RevPAR where comparable; AC-04 complete evidence and no rights breach. Threat: bed occupancy not room occupancy; changing portfolio mix. Hypothetical 24-month total project expenditure $105k (engineering, data, maintenance); annual incremental benefit $90k net of direct implementation/execution frictions; launch delay 4 months. Driver: 500 research hours × $180 net annually. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=+42.9%; at half benefit -28.6%; at zero benefit −100%; annual break-even $63.0k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.
