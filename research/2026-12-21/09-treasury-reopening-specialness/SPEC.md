# 09 — Treasury Reopening Settlement Supply Shock to Specialness

**A — Securities finance | US Treasury repo | Priority 89/100 | Proposal only**

## Testable economics
Auction announcement and settlement expand issue float at different times, potentially changing specific-issue financing scarcity.
H1: A settlement-phase reopening model reduces five-day specialness MAE by 10% over age, tenor and lagged specialness alone.
H0: candidate does not achieve preregistered improvement subject to hard constraints.
Define x_it=Q_reopen_i/F_i,t-1, known at announcement or auction result as appropriate. Panel local projection y_i,t+h-y_i,t-1=alpha_i+delta_t+beta_h x_it+gamma_h Z_it+epsilon, separate announce, auction, settlement windows; y=GC-specific rate bp. Matched controls exclude overlapping auctions; no causal claim absent pretrends.
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $145k; launch month 7; annual net operating benefit $100k, assumption $500m hypothetical financed exposure × 2 bp net annual decision value. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = -2.3%; 50% realization -51.1%; zero benefit −100%; break-even annual benefit $102.4k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.

## Requirements and acceptance
REQ-01: Validate CUSIP, announcement/result/issue timestamps, offered/accepted par, outstanding float, GC and specific repo quote and rights before calculation. AC-01: reject missing required fields/unknown units or release clock.
REQ-02: Implement Age/tenor fixed effects and trailing specialness and Matched event panel with local projections on matched decision sets. AC-02: A settlement-phase reopening model reduces five-day specialness MAE by 10% over age, tenor and lagged specialness alone.
REQ-03: Preserve hard constraints from formulation and report abstentions. AC-03: zero seeded illegal/invalid decisions, test Anticipation, unscheduled reopening, simultaneous buybacks, no quote.
NFR-01: deterministic reproducible manifest with code/config/data hashes; no unapproved raw data export. AC-04: repeated fixed-seed run produces identical outputs within declared numerical tolerance.
Domain fields: CUSIP, announcement/result/issue timestamps, offered/accepted par, outstanding float, GC and specific repo quote. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Risks: Anticipation, unscheduled reopening, simultaneous buybacks, no quote; selection and survivorship bias from incomplete populations; no causal or tradable claim without identification and executable costs.
