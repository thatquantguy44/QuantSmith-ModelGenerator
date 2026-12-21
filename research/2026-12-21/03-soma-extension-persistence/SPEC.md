# 03 — SOMA Loan Extension Persistence and Scarcity Duration

**A — Securities finance | US Treasury securities lending | Priority 95/100 | Proposal only**

## Testable economics
Auction demand alone misses persistence when an existing loan is extended rather than returned.
H1: Extension-aware features reduce next-five-business-day issue scarcity forecast pinball loss by 10% over auction-only signals.
H0: candidate does not achieve preregistered improvement subject to hard constraints.
Let E_it be observed extension amount, A_it ordinary auction accepted amount and q_it=E_it/(E_it+A_it+epsilon). Quantile regression Q_tau(y_i,t+5)=alpha_i+beta q_it+gamma log(1+A_it)+theta X_it; y is issue-level GC minus special repo rate, bp. No inference of individual borrower identity.
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $105k; launch month 5; annual net operating benefit $90k, assumption $450m hypothetical monitored financing × 2 bp net annual decision value. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = +35.7%; 50% realization -32.1%; zero benefit −100%; break-even annual benefit $66.3k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.

## Requirements and acceptance
REQ-01: Validate CUSIP, operation_type, accepted_par, extension_par, extension_fee, released_at, GC/specific repo rate and rights before calculation. AC-01: reject missing required fields/unknown units or release clock.
REQ-02: Implement Lagged specialness and ordinary auction demand and Panel quantile regression with extension share on matched decision sets. AC-02: Extension-aware features reduce next-five-business-day issue scarcity forecast pinball loss by 10% over auction-only signals.
REQ-03: Preserve hard constraints from formulation and report abstentions. AC-03: zero seeded illegal/invalid decisions, test Exercise mixed into extensions, zero amounts, missing quotes not zero.
NFR-01: deterministic reproducible manifest with code/config/data hashes; no unapproved raw data export. AC-04: repeated fixed-seed run produces identical outputs within declared numerical tolerance.
Domain fields: CUSIP, operation_type, accepted_par, extension_par, extension_fee, released_at, GC/specific repo rate. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Risks: Exercise mixed into extensions, zero amounts, missing quotes not zero; selection and survivorship bias from incomplete populations; no causal or tradable claim without identification and executable costs.
