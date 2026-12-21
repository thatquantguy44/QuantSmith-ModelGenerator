# 02 — Collateral Concentration Denominator-Cliff Stress

**A — Securities finance | US/EU collateralized financing | Priority 96/100 | Proposal only**

## Testable economics
A compliant issuer weight can breach a cap when unrelated collateral falls or is withdrawn even with unchanged issuer exposure.
H1: Reduce stressed concentration breaches by 15% at equal initial coverage and no higher carrying cost than a 2% tolerance.
H0: candidate does not achieve preregistered improvement subject to hard constraints.
For scenario s, w_js=V_js/(sum_i V_is), V_is=q_i P_is (1-h_is) if contract uses haircut-adjusted value; otherwise use contract basis. Choose buffer b_j to minimize carry subject to w_js<=L_j in approved stress set, coverage>=R, no unauthorized assets. Reject zero denominator.
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $125k; launch month 5; annual net operating benefit $120k, assumption $600m eligible collateral × 2 bp annual net avoided replacement cost. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = +52.0%; 50% realization -24.0%; zero benefit −100%; break-even annual benefit $78.9k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.

## Requirements and acceptance
REQ-01: Validate lot_id, issuer_id, valuation_basis, price, haircut, concentration_cap, scenario_id, withdrawal_status and rights before calculation. AC-01: reject missing required fields/unknown units or release clock.
REQ-02: Implement Static percentage cap check and Scenario ratio stress and buffer optimizer on matched decision sets. AC-02: Reduce stressed concentration breaches by 15% at equal initial coverage and no higher carrying cost than a 2% tolerance.
REQ-03: Preserve hard constraints from formulation and report abstentions. AC-03: zero seeded illegal/invalid decisions, test Unrelated asset shock, zero denominator, haircut basis mismatch.
NFR-01: deterministic reproducible manifest with code/config/data hashes; no unapproved raw data export. AC-04: repeated fixed-seed run produces identical outputs within declared numerical tolerance.
Domain fields: lot_id, issuer_id, valuation_basis, price, haircut, concentration_cap, scenario_id, withdrawal_status. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Risks: Unrelated asset shock, zero denominator, haircut basis mismatch; selection and survivorship bias from incomplete populations; no causal or tradable claim without identification and executable costs.
