# 06 — Cash-Collateral Reinvestment Downgrade Liquidation Policy

**A — Securities finance | US agency securities lending | Priority 92/100 | Proposal only**

## Testable economics
A downgrade in a reinvestment asset may force a sale or shorten allowed holding horizon; immediate liquidation can impose unnecessary execution losses where rules allow discretion.
H1: Within approved policy windows reduce stressed liquidation cost by 10% without any mandate or liquidity violation relative to immediate sale.
H0: candidate does not achieve preregistered improvement subject to hard constraints.
Choose sales x_it in units; min E[sum_t,i (s_it x_it + eta_i x_it^2)+lambda shortfall_t] with cumulative sales meeting verified disposition deadline D_i, x<=held, cash>=redemption floor, and no purchases of ineligible assets. s is spread cost USD/unit; eta impact USD/unit^2.
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $160k; launch month 7; annual net operating benefit $115k, assumption $575m hypothetical affected annual turnover × 2 bp net execution improvement. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = +1.8%; 50% realization -49.1%; zero benefit −100%; break-even annual benefit $112.9k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.

## Requirements and acceptance
REQ-01: Validate holding_id, rating event, policy version, position, executable quotes, liquidity needs, approved deadline and rights before calculation. AC-01: reject missing required fields/unknown units or release clock.
REQ-02: Implement Immediate sale on confirmed downgrade and Deadline-constrained liquidation schedule on matched decision sets. AC-02: Within approved policy windows reduce stressed liquidation cost by 10% without any mandate or liquidity violation relative to immediate sale.
REQ-03: Preserve hard constraints from formulation and report abstentions. AC-03: zero seeded illegal/invalid decisions, test Mandatory immediate sale, gap risk, no bids, unavailable exemption.
NFR-01: deterministic reproducible manifest with code/config/data hashes; no unapproved raw data export. AC-04: repeated fixed-seed run produces identical outputs within declared numerical tolerance.
Domain fields: holding_id, rating event, policy version, position, executable quotes, liquidity needs, approved deadline. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Risks: Mandatory immediate sale, gap risk, no bids, unavailable exemption; selection and survivorship bias from incomplete populations; no causal or tradable claim without identification and executable costs.
