# 11 — PJM Capacity Accreditation and Generator Earnings Exposure

**B — Domestic/global quant | US power equities and credit | Priority 97/100 | Proposal only**

## Testable economics
Nameplate MW differs from accredited capacity and clearing revenue; auction announcements alone are not earnings.
H1: Accredited-capacity scenarios improve next-year contracted capacity revenue MAE by 10% over nameplate MW × zonal price.
H0: candidate does not achieve preregistered improvement subject to hard constraints.
R_i=sum_z MW_i,z^accredited × price_z(USD/MW-day) × eligible days × committed_fraction minus penalties; constrain committed MW<=accredited MW; unknown commitments produce bounds. Compare changes to reported segment revenue, not aggregate equity returns.
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $120k; launch month 4; annual net operating benefit $120k, assumption $600m hypothetical monitored utility exposure × 2 bp net annual decision value. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = +66.7%; 50% realization -16.7%; zero benefit −100%; break-even annual benefit $72.0k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.

## Requirements and acceptance
REQ-01: Validate plant_id, zone, accreditation, delivery_year, auction price, commitment evidence, filing acceptance time and rights before calculation. AC-01: reject missing required fields/unknown units or release clock.
REQ-02: Implement Nameplate MW × zonal clearing price and Accreditation-adjusted revenue bridge on matched decision sets. AC-02: Accredited-capacity scenarios improve next-year contracted capacity revenue MAE by 10% over nameplate MW × zonal price.
REQ-03: Preserve hard constraints from formulation and report abstentions. AC-03: zero seeded illegal/invalid decisions, test Auction result leak, missing award, nameplate/accredited mix, double count contracts.
NFR-01: deterministic reproducible manifest with code/config/data hashes; no unapproved raw data export. AC-04: repeated fixed-seed run produces identical outputs within declared numerical tolerance.
Domain fields: plant_id, zone, accreditation, delivery_year, auction price, commitment evidence, filing acceptance time. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Risks: Auction result leak, missing award, nameplate/accredited mix, double count contracts; selection and survivorship bias from incomplete populations; no causal or tradable claim without identification and executable costs.
