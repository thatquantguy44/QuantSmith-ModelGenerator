# 01 — Money-fund repo maturity-headroom pricing

Category: A — Securities Finance | Priority 96/100 | US government money funds / Treasury repo

## Problem and decision
A higher term-repo yield can consume scarce fund maturity and liquidity headroom; choose tenors using marginal headroom rather than yield alone.

## Preregistered hypothesis and falsification
Candidate outperforms credible baseline on independent eligible holdout only if: 5% lower modeled opportunity cost at equal liquidity; zero rule/mandate violations in replay and stress. Otherwise fail or inconclusive for insufficient support. Business value: $600m average eligible cash x 2 bp annual net improvement (hypothetical).

## Mathematical design
max sum_j x_j r_j d_j/365 - costs; sum x_j = cash; sum x_j m_j + existing WAM numerator <= WAM_limit*A; impose analogous WAL and daily/weekly liquidity inequalities. x_j cash, r_j annual yield, d_j actual accrual days, m_j rule-specific maturity days, A total assets. Existing holdings and liquidity classifications are fixed at decision; no legal limit inferred.

## Methods
Baseline: Highest eligible net yield with static buffer. Suggested candidate: Linear program with dual prices for separate WAM/WAL and liquidity limits. Advanced challenger: Scenario optimization under redemption and future rate uncertainty.

## Data and timing
Public: N-MFP monthly snapshots and rule text; no contemporaneous fund orders or executable quotes.
Licensed: Tenor-specific executable repo quotes and asset liquidity classes.
Permissioned: Authorized cash forecast, fund mandate, holdings and approved classification.
Decision clock: At each quote decision; holdings effective and ingested by cutoff; N-MFP only after public dissemination, not month-end.
Leakage/survivorship: Future redemptions, stale fund assets and mixing legal maturities with accrual days.
- https://www.sec.gov/newsroom/whats-new/2507-form-n-mfp-data-sets — public source page checked 2026-12-28; access does not imply redistribution rights.
- https://www.law.cornell.edu/cfr/text/17/270.2a-7 — public source page checked 2026-12-28; access does not imply redistribution rights.
- https://www.financialresearch.gov/short-term-funding-monitor/datasets/repo/ — public source page checked 2026-12-28; access does not imply redistribution rights.

## Economics and feasibility
All values USD thousands, assumptions only: 24-month build/data/maintenance cost 120; annual benefit 120 net of incremental execution frictions, launch delay 5 months; driver $600m average eligible cash x 2 bp annual net improvement. Undiscounted ROI = (B*(24-d)/12-C)/C = +58.3%; at 50% benefit -20.8%; zero benefit -100%; break-even annual benefit 75.8k. Capacity and value are not demonstrated; estimate spreads, fees, market impact, opportunity cost and adoption before approval.
Difficulty/production: Medium; high synthetic feasibility, conditional live. Publication potential: Empirical shadow price of regulatory maturity headroom; originality unverified. Novelty: Unlike prior LCR/NSFR and MMF rollover concentration, decision is lender fund tenor selection under maturity constraints.

## Status
Design only; empirical work, access, rights review and runtime implementation BLOCKED. No actual trading, measured savings or deployment.
