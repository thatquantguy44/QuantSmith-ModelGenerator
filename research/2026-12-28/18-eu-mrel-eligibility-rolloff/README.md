# 18 — EU bank MREL eligibility roll-off and non-call spread

Category: B — Domestic & Global Markets | Priority 90/100 | European bank senior nonpreferred credit

## Problem and decision
A bond may lose eligible-liability recognition before final maturity; model rollover headroom and call decisions separately from ordinary debt maturity.

## Preregistered hypothesis and falsification
Candidate outperforms credible baseline on independent eligible holdout only if: 10% lower Brier score for non-call at scheduled date, retain all eligible called/noncalled bonds. Otherwise fail or inconclusive for insufficient support. Business value: $180m monitored credit exposure x 5 bp decision value (hypothetical).

## Mathematical design
H_t=E_t-R_t; E_t=sum_i N_i I(eligible_i(t))+approved capital; R requirement in same currency/basis; for issuer decision model P(noncall_i)=logit(a+b*H_t+c*refinancing_cost+X); N nominal; eligibility and legal permission separately verified.

## Methods
Baseline: Lagged spreads and years to call. Suggested candidate: Eligibility timeline plus hierarchical logistic hazard. Advanced challenger: Competing-risk call/refinance model with uncertainty in institution-level requirements.

## Data and timing
Public: EBA Dec 2 dashboard is aggregate and reports roll-over needs; not issuer-specific permission or holdings.
Licensed: Bond prospectuses, historical executable spreads, call notices.
Permissioned: Optional approved credit portfolio and scenario limits.
Decision clock: At issuer disclosure or resolution authority publication; call announcement only once released.
Leakage/survivorship: Conditioning only on called bonds, assuming call date equals eligibility roll-off, lookahead on approval.
- https://www.eba.europa.eu/publications-and-media/press-releases/latest-eba-mrel-dashboard-shows-stable-requirements-and-continued-preference-bail-resolution — public source page checked 2026-12-28; access does not imply redistribution rights.

## Economics and feasibility
All values USD thousands, assumptions only: 24-month build/data/maintenance cost 135; annual benefit 90 net of incremental execution frictions, launch delay 7 months; driver $180m monitored credit exposure x 5 bp decision value. Undiscounted ROI = (B*(24-d)/12-C)/C = -5.6%; at 50% benefit -52.8%; zero benefit -100%; break-even annual benefit 95.3k. Capacity and value are not demonstrated; estimate spreads, fees, market impact, opportunity cost and adoption before approval.
Difficulty/production: High; issuer data and legal approval needed. Publication potential: Regulatory maturity economics versus callable credit pricing; originality unverified. Novelty: Unlike EU covered/unsecured refinancing: MREL recognition clock and non-call hazard.

## Status
Design only; empirical work, access, rights review and runtime implementation BLOCKED. No actual trading, measured savings or deployment.
