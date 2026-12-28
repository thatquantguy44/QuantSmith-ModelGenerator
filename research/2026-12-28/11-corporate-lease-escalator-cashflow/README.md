# 11 — US operating-lease CPI escalator exposure

Category: B — Domestic & Global Markets | Priority 97/100 | US retail and logistics equities/credit

## Problem and decision
Reported lease liabilities omit some future variable rent exposure; identify contractual escalation sensitivity and its effect on operating cash flow.

## Preregistered hypothesis and falsification
Candidate outperforms credible baseline on independent eligible holdout only if: 10% lower next-year rent cash-flow MAE at >=60% issuer coverage; 98% clause extraction precision. Otherwise fail or inconclusive for insufficient support. Business value: $250m monitored exposure x 5 bp annual decision value (hypothetical).

## Mathematical design
DeltaRent_s=sum_b A_b r_b [clip(beta_b*pi_s,floor_b,cap_b)]*eligible_fraction_b; A area, r base rent per area, beta CPI linkage, pi inflation, floors/caps contractual growth, fraction reset within horizon. Fixed and variable components separate; no assumed clause when absent.

## Methods
Baseline: Lagged rent expense and headline CPI. Suggested candidate: Evidence-backed lease cohort cash-flow bridge. Advanced challenger: Partial-ID hierarchical panel with reset and cap/floor uncertainty.

## Data and timing
Public: EDGAR filings available; clause granularity and issuer coverage uncertain, XBRL alone insufficient.
Licensed: Issuer estimates and historical equity/credit prices.
Permissioned: Optional approved portfolio exposure for shadow decisions.
Decision clock: At first filing dissemination; next-quarter forecasts exclude later lease revisions and CPI releases.
Leakage/survivorship: Lease disclosure survivorship, renewal selection, double-counting variable rent.
- https://www.sec.gov/search-filings/edgar-application-programming-interfaces — public source page checked 2026-12-28; access does not imply redistribution rights.

## Economics and feasibility
All values USD thousands, assumptions only: 24-month build/data/maintenance cost 115; annual benefit 125 net of incremental execution frictions, launch delay 4 months; driver $250m monitored exposure x 5 bp annual decision value. Undiscounted ROI = (B*(24-d)/12-C)/C = +81.2%; at 50% benefit -9.4%; zero benefit -100%; break-even annual benefit 69.0k. Capacity and value are not demonstrated; estimate spreads, fees, market impact, opportunity cost and adoption before approval.
Difficulty/production: Medium; high public prototype. Publication potential: Inflation pass-through through contractual operating leverage; originality unverified. Novelty: Unlike corporate debt swap adjustments and REIT rent renewal, focus on tenant-side indexed contractual expense.

## Status
Design only; empirical work, access, rights review and runtime implementation BLOCKED. No actual trading, measured savings or deployment.
