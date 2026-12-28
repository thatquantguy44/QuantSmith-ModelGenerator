# 16 — Treasury futures cheapest-to-deliver switch-aware DV01 hedge

Category: B — Domestic & Global Markets | Priority 92/100 | US rates futures and bond portfolios

## Problem and decision
Static futures hedge DV01 may fail when cheapest-to-deliver changes as yields and carry move; hedge against the distribution of deliverable exposures.

## Preregistered hypothesis and falsification
Candidate outperforms credible baseline on independent eligible holdout only if: 10% lower hedge P&L RMSE at comparable cost and margin; zero position cap breaches. Otherwise fail or inconclusive for insufficient support. Business value: $500m eligible annual hedge turnover x 2 bp net (hypothetical).

## Mathematical design
min_x sum_s p_s (DV01_port,s - x*DV01_ctd(s)/CF_ctd(s))^2 + lambda*c*abs(x-x0); x integer futures contracts with consistent par scaling; c cost, CF conversion factor, p scenario weights; CTD chosen by minimum delivery cost including carry; margin and position caps.

## Methods
Baseline: Current CTD DV01 hedge. Suggested candidate: Scenario CTD selection and integer hedge sizing. Advanced challenger: Robust multi-key-rate hedge across delivery option regimes.

## Data and timing
Public: CME publishes conversion factors, Treasury security metadata; synchronized cash/futures execution quotes required.
Licensed: Executable bond/futures quotes, carry/financing curve and margin assumptions.
Permissioned: Approved bond risk exposure and hedge limits.
Decision clock: At rebalance using then-published delivery basket and quotes; no ex-post delivered security.
Leakage/survivorship: Lookahead from realized delivery, stale cash marks, inconsistent notional units.
- https://www.cmegroup.com/trading/interest-rates/us-treasury-futures-conversion-factor-lookup-tables.html — public source page checked 2026-12-28; access does not imply redistribution rights.
- https://fiscaldata.treasury.gov/datasets/treasury-securities-auctions-data/auctions — public source page checked 2026-12-28; access does not imply redistribution rights.

## Economics and feasibility
All values USD thousands, assumptions only: 24-month build/data/maintenance cost 145; annual benefit 100 net of incremental execution frictions, launch delay 7 months; driver $500m eligible annual hedge turnover x 2 bp net. Undiscounted ROI = (B*(24-d)/12-C)/C = -2.3%; at 50% benefit -51.1%; zero benefit -100%; break-even annual benefit 102.4k. Capacity and value are not demonstrated; estimate spreads, fees, market impact, opportunity cost and adoption before approval.
Difficulty/production: High; conditional on quotes and execution. Publication potential: Delivery optionality and practical rate hedging; originality unverified. Novelty: Unlike futures delivery inventory reservation and cross-margin decay: cash portfolio DV01 hedge discontinuity.

## Status
Design only; empirical work, access, rights review and runtime implementation BLOCKED. No actual trading, measured savings or deployment.
