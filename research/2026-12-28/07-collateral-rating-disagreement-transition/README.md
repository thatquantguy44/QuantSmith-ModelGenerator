# 07 — Split-rating collateral eligibility transition

Category: A — Securities Finance | Priority 90/100 | US/EU corporate bond collateral

## Problem and decision
A disagreement between agencies may predict loss of collateral eligibility under approved rating aggregation rules; prioritize proactive replacement without guessing ratings.

## Preregistered hypothesis and falsification
Candidate outperforms credible baseline on independent eligible holdout only if: 10% lower stressed forced-substitution cost at comparable carry; zero seeded eligibility breaches. Otherwise fail or inconclusive for insufficient support. Business value: $450m average affected eligible collateral x 2 bp net (hypothetical).

## Mathematical design
min_x c*x+E[p*(R-V_s(x))_+]; V_s=sum_i q_i v_i h_i^adj I(approved_rule(ratings_i,s)); x replacements; q quantity, v price, h^adj haircut multiplier, R required value; eligible substitutes, issuer limits and coverage mandatory.

## Methods
Baseline: Current approved composite rating only. Suggested candidate: Ordered rating transition model with disagreement features. Advanced challenger: Multi-agency correlated transition scenarios and robust replacement allocation.

## Data and timing
Public: Public filings and aggregate repo context; no validated multi-agency historical rating series.
Licensed: Timestamped rating announcements, bond prices, eligibility feeds.
Permissioned: Approved agency mapping rule, collateral holdings and substitution costs.
Decision clock: At rating notification or daily review after actual release; withdrawn ratings retain explicit unknown status.
Leakage/survivorship: Restated rating histories and hindsight-selected agencies; ratings not equivalent to eligibility.
- https://www.sec.gov/search-filings/edgar-application-programming-interfaces — public source page checked 2026-12-28; access does not imply redistribution rights.
- https://www.financialresearch.gov/short-term-funding-monitor/datasets/repo/ — public source page checked 2026-12-28; access does not imply redistribution rights.

## Economics and feasibility
All values USD thousands, assumptions only: 24-month build/data/maintenance cost 140; annual benefit 90 net of incremental execution frictions, launch delay 7 months; driver $450m average affected eligible collateral x 2 bp net. Undiscounted ROI = (B*(24-d)/12-C)/C = -8.9%; at 50% benefit -54.5%; zero benefit -100%; break-even annual benefit 98.8k. Capacity and value are not demonstrated; estimate spreads, fees, market impact, opportunity cost and adoption before approval.
Difficulty/production: High; licensing and mandate review. Publication potential: Value of disagreement under contractual rating rules; originality unverified. Novelty: Unlike eligibility compiler and downgrade liquidation: multi-agency transition before forced collateral substitution.

## Status
Design only; empirical work, access, rights review and runtime implementation BLOCKED. No actual trading, measured savings or deployment.
