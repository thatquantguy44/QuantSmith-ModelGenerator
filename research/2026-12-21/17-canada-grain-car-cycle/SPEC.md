# 17 — Canadian Grain Rail Car-Cycle Congestion and Prairie Basis

**B — Domestic/global quant | Canada grain / rail equities | Priority 91/100 | Proposal only**

## Testable economics
Rail car circulation time can limit throughput even with adequate grain stocks; aggregate exports may miss transport bottlenecks.
H1: Car-cycle-derived throughput pressure improves next-month prairie cash-to-futures basis MAE by 10% versus inventory/seasonality.
H0: candidate does not achieve preregistered improvement subject to hard constraints.
K_t=N_t q/T_t tonnes/day, N available cars, q tonnes/car, T cycle days; slack G_t=max(0,D_t-K_t). Regress basis on lagged G and storage/price controls; bound K if N or q unavailable; no inference of shipment availability from allocated cars alone.
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $125k; launch month 6; annual net operating benefit $90k, assumption $450m hypothetical annual exposure × 2 bp net decision value. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = +8.0%; 50% realization -46.0%; zero benefit −100%; break-even annual benefit $83.3k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.

## Requirements and acceptance
REQ-01: Validate crop_week, reported car cycles, cars in service or proxy, load factor, shipments, stocks, regional cash prices and rights before calculation. AC-01: reject missing required fields/unknown units or release clock.
REQ-02: Implement Seasonal basis and regional inventory model and Physical throughput proxy and error correction on matched decision sets. AC-02: Car-cycle-derived throughput pressure improves next-month prairie cash-to-futures basis MAE by 10% versus inventory/seasonality.
REQ-03: Preserve hard constraints from formulation and report abstentions. AC-03: zero seeded illegal/invalid decisions, test Weather disruption, double-counted cars, cycle zero, crop-year rollover.
NFR-01: deterministic reproducible manifest with code/config/data hashes; no unapproved raw data export. AC-04: repeated fixed-seed run produces identical outputs within declared numerical tolerance.
Domain fields: crop_week, reported car cycles, cars in service or proxy, load factor, shipments, stocks, regional cash prices. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Risks: Weather disruption, double-counted cars, cycle zero, crop-year rollover; selection and survivorship bias from incomplete populations; no causal or tradable claim without identification and executable costs.
