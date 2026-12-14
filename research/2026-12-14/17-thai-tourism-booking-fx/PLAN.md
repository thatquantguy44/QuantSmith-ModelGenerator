# PLAN — Thai Tourism Forward Bookings and Baht Receipt Risk
B — Domestic/global quant | Thailand EM FX | ID 17
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

## Architecture
Source adapter → immutable source/event ledger → as-of view → typed thai_tourism_booking_fx features → baseline → candidate → paired holdout → economics and evidence review.
Inputs: BOT booking/occupancy release, arrivals, receipts, FX and tourism season; first release timestamp, quarter ahead target.
Define exact field units and join keys before coding. Missingness is not zero; late corrections retained as new vintages. Public proxy does not establish granular access.
## Model choices
Baseline seasonal arrivals and FX history; candidate mixed-frequency distributed lag; advanced hierarchical regional booking state-space and quantile FX model. Compare same decision universe, costs and constraints. R_{t+h}=Σ_r N_{r,t+h} s_{r,t+h}; R=THB receipts, N=visitor stays, s=THB per stay; regional booking rates predict N subject to capacity; FX hedge evaluated separately.
## Controls
Stress bookings not realized stays; receipt data release vintages needed. Fixture: booking spike with cancellations and unavailable receipt vintage. REQ-01→T01/T02, REQ-02→T03, REQ-03→T04, REQ-04→T05, NFR→T02/T06. No live execution. medium/high public nowcast, conditional FX.
