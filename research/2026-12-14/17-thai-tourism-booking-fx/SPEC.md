# SPEC — Thai Tourism Forward Bookings and Baht Receipt Risk
B — Domestic/global quant | Thailand EM FX | ID 17
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

## Decision and H1
Visitor arrivals are backward-looking; advance bookings may predict service-export cash receipts. Assess next-quarter THB risk using booking signal rather than total arrivals alone. Advance bookings improve next-quarter tourism-receipts nowcast RMSE 10% and FX risk calibration relative to arrivals-only baseline.
H0: no material improvement against seasonal arrivals and FX history at equal feasible cost/risk.
## Formulation
`R_{t+h}=Σ_r N_{r,t+h} s_{r,t+h}; R=THB receipts, N=visitor stays, s=THB per stay; regional booking rates predict N subject to capacity; FX hedge evaluated separately.`
## Data contract
BOT booking/occupancy release, arrivals, receipts, FX and tourism season; first release timestamp, quarter ahead target. Required metadata: source_id, entity/instrument ID, effective_at, published_at, received_at, available_at=max(publication, authorized receipt), vintage_id, unit, license. Unknown time => quarantine.
## Requirements
- REQ-01 reconstruct decision-time states from specified input.
- REQ-02 implement seasonal arrivals and FX history with feasible costs.
- REQ-03 implement mixed-frequency distributed lag and compare hierarchical regional booking state-space and quantile FX model only after baseline.
- REQ-04 evaluate ≥10% receipts RMSE reduction; FX Brier noninferior.
- NFR-01 deterministic replay, versioned units, no future joins.
- NFR-02 no unauthorized data/actions; abstain on invalid permissions.
## Acceptance
AC-01 fixture booking spike with cancellations and unavailable receipt vintage rejected or handled as specified; AC-02 comparator independently reproduces economics; AC-03 heldout gate ≥10% receipts RMSE reduction; FX Brier noninferior; AC-04 complete evidence and no rights breach. Threat: bookings not realized stays; receipt data release vintages needed. Hypothetical 24-month total project expenditure $125k (engineering, data, maintenance); annual incremental benefit $80k net of direct implementation/execution frictions; launch delay 5 months. Driver: $40m eligible FX hedge × 20 bp annual net. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=+1.3%; at half benefit -49.3%; at zero benefit −100%; annual break-even $78.9k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.
