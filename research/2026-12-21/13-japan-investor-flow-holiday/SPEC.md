# 13 — Japan Foreign Securities Flow Holiday and Sign Harmonization

**B — Domestic/global quant | Japan FX and global rates | Priority 95/100 | Proposal only**

## Testable economics
Weekly cross-border transaction totals vary with trading-day count, reporting coverage and historical sign conventions.
H1: Calendar- and sign-normalized flow innovations lower one-week USD/JPY realized-volatility RMSE by 10% versus raw weekly flow and volatility history.
H0: candidate does not achieve preregistered improvement subject to hard constraints.
Normalize f_t=s_t F_t/n_t where s is published sign convention, n actual eligible business days; z_t=(f_t-rolling median)/MAD with training-only seasonal groups. Fit log RV_t+1=alpha+beta z_t+gamma log RV_t. Reject n=0 or incompatible coverage.
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $105k; launch month 5; annual net operating benefit $85k, assumption $425m hypothetical hedge exposure × 2 bp net annual value. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = +28.2%; 50% realization -35.9%; zero benefit −100%; break-even annual benefit $66.3k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.

## Requirements and acceptance
REQ-01: Validate report_date, period_start/end, transaction category, flow JPY, sign regime, holiday count, FX observations and rights before calculation. AC-01: reject missing required fields/unknown units or release clock.
REQ-02: Implement Raw weekly net flow plus lagged RV and Calendar-normalized robust regression on matched decision sets. AC-02: Calendar- and sign-normalized flow innovations lower one-week USD/JPY realized-volatility RMSE by 10% versus raw weekly flow and volatility history.
REQ-03: Preserve hard constraints from formulation and report abstentions. AC-03: zero seeded illegal/invalid decisions, test Pre-2014 sign inversion, holiday shortened week, revision, investor coverage changes.
NFR-01: deterministic reproducible manifest with code/config/data hashes; no unapproved raw data export. AC-04: repeated fixed-seed run produces identical outputs within declared numerical tolerance.
Domain fields: report_date, period_start/end, transaction category, flow JPY, sign regime, holiday count, FX observations. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Risks: Pre-2014 sign inversion, holiday shortened week, revision, investor coverage changes; selection and survivorship bias from incomplete populations; no causal or tradable claim without identification and executable costs.
