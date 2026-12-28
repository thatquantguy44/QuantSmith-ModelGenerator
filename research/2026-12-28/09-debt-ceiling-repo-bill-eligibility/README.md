# 09 — Debt-ceiling bill maturity collateral substitution premium

Category: A — Securities Finance | Priority 88/100 | US Treasury bill repo / money markets

## Problem and decision
Bill payment-date risk may change collateral acceptance and substitution behavior even before payment delay; isolate maturity-specific collateral financing effect from general rate pressure.

## Preregistered hypothesis and falsification
Candidate outperforms credible baseline on independent eligible holdout only if: 10% lower issue-spread MAE in held-out debt-limit episode; otherwise inconclusive, no causal claim without pretrend/placebo support. Otherwise fail or inconclusive for insufficient support. Business value: $425m eligible monitored exposure x 2 bp hypothetical annual value (hypothetical).

## Mathematical design
y_it=alpha_i+gamma_t+beta*p_it+theta X_it+e_it; p_it scenario probability maturity falls in contemporaneously published X-date window; y issue repo spread versus matched bills or acceptance indicator. p in [0,1], predefine windows, no actual X-date hindsight.

## Methods
Baseline: GC rate and residual maturity. Suggested candidate: Matched bill panel with date fixed effects. Advanced challenger: Partial-ID event study with X-date intervals and episode holdouts.

## Data and timing
Public: Auction metadata and aggregate repo rates; Fed 2017 paper studies cash bill yields, not proposed repo acceptance effect.
Licensed: Issue-level repo rates, timestamped eligible collateral lists.
Permissioned: Approved quote and collateral acceptance observations for execution test.
Decision clock: At quote or daily risk review using then-published X-date projections only; OFR after published lag.
Leakage/survivorship: Revised X-date forecasts, small number of episodes, endogenous policy timing.
- https://fiscaldata.treasury.gov/datasets/treasury-securities-auctions-data/auctions — public source page checked 2026-12-28; access does not imply redistribution rights.
- https://www.financialresearch.gov/short-term-funding-monitor/datasets/repo/ — public source page checked 2026-12-28; access does not imply redistribution rights.
- https://www.federalreserve.gov/econres/feds/take-it-to-the-limit-the-debt-ceiling-and-treasury-yields.htm — public source page checked 2026-12-28; access does not imply redistribution rights.
- https://www.newyorkfed.org/markets/data-hub — public source page checked 2026-12-28; access does not imply redistribution rights.

## Economics and feasibility
All values USD thousands, assumptions only: 24-month build/data/maintenance cost 145; annual benefit 85 net of incremental execution frictions, launch delay 8 months; driver $425m eligible monitored exposure x 2 bp hypothetical annual value. Undiscounted ROI = (B*(24-d)/12-C)/C = -21.8%; at 50% benefit -60.9%; zero benefit -100%; break-even annual benefit 108.8k. Capacity and value are not demonstrated; estimate spreads, fees, market impact, opportunity cost and adoption before approval.
Difficulty/production: High; historical issue quotes and power unresolved. Publication potential: Debt limit risk transmission from cash bills into collateral markets; originality unverified. Novelty: Unlike tax flow reserve drain and Treasury reopening supply: maturity-specific collateral acceptance under payment uncertainty.

## Status
Design only; empirical work, access, rights review and runtime implementation BLOCKED. No actual trading, measured savings or deployment.
