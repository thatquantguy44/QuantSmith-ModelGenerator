---
name: thai-tourism-booking-fx
description: "Research procedure for Thai Tourism Forward Bookings and Baht Receipt Risk"
---
# SKILL — Thai Tourism Forward Bookings and Baht Receipt Risk
B — Domestic/global quant | Thailand EM FX | ID 17
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

Trigger: Assess next-quarter THB risk using booking signal rather than total arrivals alone.
1. Confirm hypothesis and authorized clock/fields: BOT booking/occupancy release, arrivals, receipts, FX and tourism season; first release timestamp, quarter ahead target..
2. Register sources and units; build fixture booking spike with cancellations and unavailable receipt vintage.
3. Calculate R_{t+h}=Σ_r N_{r,t+h} s_{r,t+h}; R=THB receipts, N=visitor stays, s=THB per stay; regional booking rates predict N subject to capacity; FX hedge evaluated separately.
4. Reproduce seasonal arrivals and FX history; implement mixed-frequency distributed lag; ablate hierarchical regional booking state-space and quantile FX model.
5. Evaluate ≥10% receipts RMSE reduction; FX Brier noninferior; stress bookings not realized stays; receipt data release vintages needed; report negative/inconclusive results.
6. Produce manifest, claims, metrics and HANDOFF. If data absent, BLOCKED, not invented. Reusable units/temporal and evaluation modules; no executable skill currently installed.
