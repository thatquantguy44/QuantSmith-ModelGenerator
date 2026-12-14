# WORKFLOW — Spain Hotel Occupancy–Room-Rate Mix Earnings Nowcast
B — Domestic/global quant | Spain and European hotel equities | ID 13
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

1. Hypothesis Fixed-mix occupancy and ADR components improve quarterly revenue forecast MAE 10% over tourist-night growth.
2. Source gate: INE regional/category ADR, room occupancy/RevPAR, issuer location mix, financials; use vintage published monthly after release.; block unknown rights and missing time.
3. Freeze as-of input and run fixture zero occupancy, category reweighting with unchanged rates.
4. Independent baseline national overnight stay growth; candidate fixed-weight decomposition and distributed lag panel and optional hierarchical region/category state-space with capacity changes.
5. Paired holdout and full net costs; evaluate ≥10% lower revenue MAE; reconcile reported RevPAR where comparable; challenge bed occupancy not room occupancy; changing portfolio mix.
6. Publish evidence and review, not trade. Failure path: BLOCKED if missing, reject if gate fails; archive all runs with version hashes.
```mermaid
flowchart LR
 S[Source gate]-->T[As-of snapshot]-->B[Baseline]-->C[Candidate]-->E{Gate}
 E--Pass-->R[Human review]
 E--Fail-->N[Negative result]
```
