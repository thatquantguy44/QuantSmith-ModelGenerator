# 05 — Securities-loan withholding recovery cash duration

Category: A — Securities Finance | Priority 92/100 | US-source distributions / cross-border owners

## Problem and decision
The economic cost of withholding includes the time before a documented correction or refund; distinguish legally recoverable amounts from cash already received.

## Preregistered hypothesis and falsification
Candidate outperforms credible baseline on independent eligible holdout only if: 10% more verified recovered PV per review hour at equal staffing; zero seeded ineligible claims recommended. Otherwise fail or inconclusive for insufficient support. Business value: 900 eligible review cases x $100 incremental net recovery (hypothetical).

## Mathematical design
PV_loss=W-sum_k p_k R_k/(1+r)^(t_k/365); W withheld cash, R_k eligible refund in scenario k, t_k days to receipt, r discount rate; sum p_k<=1, R_k<=W, no claim without verified eligibility. Compare authorized review priority by recoverable PV per analyst hour.

## Methods
Baseline: Rank by gross withheld amount. Suggested candidate: Competing-risk recovery timing and evidence-based priority. Advanced challenger: Robust interval recovery with administrative censoring and tax review.

## Data and timing
Public: IRS guidance describes substitute payments and withholding; no refund eligibility or timing for any specific owner.
Licensed: Tax event reference feed and official FX marks.
Permissioned: Approved tax documentation, claim status, cash receipts and adjudicated eligibility.
Decision clock: At payment posting or claim status update; never use eventual refund amount until posted.
Leakage/survivorship: Informative censoring, treaty assumptions, survivor-only successful claims.
- https://www.irs.gov/irm/part4/irm_04-010-021 — public source page checked 2026-12-28; access does not imply redistribution rights.
- https://www.sec.gov/search-filings/edgar-application-programming-interfaces — public source page checked 2026-12-28; access does not imply redistribution rights.

## Economics and feasibility
All values USD thousands, assumptions only: 24-month build/data/maintenance cost 125; annual benefit 90 net of incremental execution frictions, launch delay 6 months; driver 900 eligible review cases x $100 incremental net recovery. Undiscounted ROI = (B*(24-d)/12-C)/C = +8.0%; at 50% benefit -46.0%; zero benefit -100%; break-even annual benefit 83.3k. Capacity and value are not demonstrated; estimate spreads, fees, market impact, opportunity cost and adoption before approval.
Difficulty/production: High; conditional tax review. Publication potential: Cash duration and administrative friction in withholding economics; originality unverified. Novelty: Unlike manufactured dividends and fee FX attribution, target is time-to-recovery after withholding.

## Status
Design only; empirical work, access, rights review and runtime implementation BLOCKED. No actual trading, measured savings or deployment.
