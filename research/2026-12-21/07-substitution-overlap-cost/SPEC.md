# 07 — Repo Substitution In-Flight Collateral Overlap Cost

**A — Securities finance | US DVP and bilateral repo | Priority 91/100 | Proposal only**

## Testable economics
Replacement collateral may be reserved before original collateral is confirmed released, temporarily increasing encumbrance.
H1: Reduce overlap-value-hours by 15% at equal completed substitutions and zero incremental coverage deficits.
H0: candidate does not achieve preregistered improvement subject to hard constraints.
For substitution k, O_k=int max(0,V_old_enc(t)+V_new_enc(t)-R_k(t))dt in USD-hours relative to required encumbrance R; minimize sum_k c_k O_k/(365*24)+transfer fees, c annual opportunity rate. Coverage and authorized release remain hard constraints.
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $130k; launch month 5; annual net operating benefit $110k, assumption $550m average annual-equivalent avoidable encumbrance × 2 bp net carry. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = +34.0%; 50% realization -33.0%; zero benefit −100%; break-even annual benefit $82.1k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.

## Requirements and acceptance
REQ-01: Validate substitution_id, original_lot, replacement_lot, reserve/settle/release times, coverage, transfer fee, cutoffs and rights before calculation. AC-01: reject missing required fields/unknown units or release clock.
REQ-02: Implement First-available replacement and immediate reservation and Event replay plus feasible start-time optimization on matched decision sets. AC-02: Reduce overlap-value-hours by 15% at equal completed substitutions and zero incremental coverage deficits.
REQ-03: Preserve hard constraints from formulation and report abstentions. AC-03: zero seeded illegal/invalid decisions, test Late original release, replacement fail, duplicate events, missing finality.
NFR-01: deterministic reproducible manifest with code/config/data hashes; no unapproved raw data export. AC-04: repeated fixed-seed run produces identical outputs within declared numerical tolerance.
Domain fields: substitution_id, original_lot, replacement_lot, reserve/settle/release times, coverage, transfer fee, cutoffs. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Risks: Late original release, replacement fail, duplicate events, missing finality; selection and survivorship bias from incomplete populations; no causal or tradable claim without identification and executable costs.
