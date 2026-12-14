# WORKFLOW — Thai Tourism Forward Bookings and Baht Receipt Risk
B — Domestic/global quant | Thailand EM FX | ID 17
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

1. Hypothesis Advance bookings improve next-quarter tourism-receipts nowcast RMSE 10% and FX risk calibration relative to arrivals-only baseline.
2. Source gate: BOT booking/occupancy release, arrivals, receipts, FX and tourism season; first release timestamp, quarter ahead target.; block unknown rights and missing time.
3. Freeze as-of input and run fixture booking spike with cancellations and unavailable receipt vintage.
4. Independent baseline seasonal arrivals and FX history; candidate mixed-frequency distributed lag and optional hierarchical regional booking state-space and quantile FX model.
5. Paired holdout and full net costs; evaluate ≥10% receipts RMSE reduction; FX Brier noninferior; challenge bookings not realized stays; receipt data release vintages needed.
6. Publish evidence and review, not trade. Failure path: BLOCKED if missing, reject if gate fails; archive all runs with version hashes.
```mermaid
flowchart LR
 S[Source gate]-->T[As-of snapshot]-->B[Baseline]-->C[Candidate]-->E{Gate}
 E--Pass-->R[Human review]
 E--Fail-->N[Negative result]
```
