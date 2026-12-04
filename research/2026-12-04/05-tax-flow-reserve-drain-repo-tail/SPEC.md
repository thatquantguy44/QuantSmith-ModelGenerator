# SPEC — Treasury Tax-Flow Reserve Drain and Repo Tail Alerts
QMG-20261204-05 | A — Securities finance | US secured dollar funding | Draft v0.1

## Problem and decision
Treasury cash flows may drain reserve balances, but calendar-only predictors miss the size and timing of tax receipts and outlays. Adjust next-session funding contingency buffer after public cash-flow surprises.

## Falsifiable H1
Release-aligned cash-flow innovations improve upper-quantile repo spread forecasts by 10% versus calendar and lagged spread predictors.
H0: no incremental out-of-sample decision value versus feasible baseline.

## Mathematics
```text
q_tau(s_t+h)=alpha+beta*deltaTGA_t+gamma*reserves_v+theta'X_t; s repo spread in bps, deltaTGA daily net USD cash flow, reserves latest public weekly vintage; no same-day observations; tau=.95.
``

## Data and clock
Grain: publication event × next eligible session. Required: Daily TGA receipts/outlays, H.4.1 reserve vintages, OFR repo rates, policy/calendar controls, bid/ask proxy. DTS ordinarily next-business-day by 16:00 ET; H.4.1 Thursday afternoon; OFR cleared/tri-party lags; next available session only. Persist observed_at, published_at, available_at, ingest_at, immutable vintage, source, license, units and timezone; available_at <= decision_at. Missing timestamps block affected evaluation.

## Baseline / model / advanced
- Baseline: Calendar dummy plus lagged spread quantile.
- Candidate: Quantile regression with flow surprise relative to rolling seasonal expectation.
- Advanced: Mixed-frequency state-space quantile model with structural breaks.
- Evaluation: Pinball loss, coverage, false alarms, economic contingency cost.
- Go/no-go: 10% lower held-out pinball loss and coverage within ±3 percentage points; risk alert only if tradability unverified.
- Main risk: Treasury cash flows endogenous to debt management; reserve data weekly, not intraday; calendar confounding.
- Negative tests: Shift release forward illegally and require rejection; holiday lag; placebo unrelated cash categories.

## Capacity, economics and publication
Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $120k; annual operating benefit after direct incremental execution costs $100k; launch delay 4 months; benefit accrued uniformly for 20 months = $166.7k. Net project ROI=(benefit−cost)/cost=+38.9%; half-benefit sensitivity -30.6%; zero benefit −100%. Lever: reduced contingency funding costs. $1bn contingent funding × 1 bp annual avoided premium = $100k; validate substitute pricing and event frequency. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.
Difficulty: Medium. Production feasibility: High for lag-safe monitoring. Publication potential: Fiscal-monetary plumbing and tail forecasting; novelty against papers unproven. Archive comparison: Prior calendar arbitrage and issuance-dealer capacity used dates or issuance supply; this uses released realized fiscal cash-flow surprises, not advance quarter-end funding.

## Source ladder
- [Treasury Daily Treasury Statement](https://fiscaldata.treasury.gov/datasets/daily-treasury-statement/) — Daily deposits, withdrawals and operating cash; distinguish observation day and release timestamp. (page checked 2026-12-04).
- [Treasury receipts and outlays release timing](https://home.treasury.gov/data/receipts-outlays) — DTS available by 4 pm next business day; no same-day foresight. (page checked 2026-12-04).
- [Federal Reserve H.4.1 release](https://www.federalreserve.gov/releases/h41/about.htm) — Normally released Thursday around 4:30 pm Eastern; weekly reserve information. (page checked 2026-12-04).
- [OFR repo data](https://www.financialresearch.gov/short-term-funding-monitor/datasets/repo/) — Daily aggregated repo rate/volume series; cleared typically one day lag, tri-party two days; suppression and publication holidays. (page checked 2026-12-04).
Licensed: Licensed executable secured funding quotes and intraday reserve proxies. Permissioned: Approved funding buffer costs and executed trades. No raw data downloaded or redistribution rights established; official reference links do not imply sufficient granular data.

## Requirements / acceptance
- REQ-01: schema at publication event × next eligible session; AC-01: reject unavailable/revised-forward observations and unit mismatches.
- REQ-02: implement Calendar dummy plus lagged spread quantile; AC-02: reconcile synthetic baseline and decision costs, with matched feasible opportunities.
- REQ-03: implement Quantile regression with flow surprise relative to rolling seasonal expectation; AC-03: reproduce frozen holdout and meet gate: 10% lower held-out pinball loss and coverage within ±3 percentage points; risk alert only if tradability unverified.
- REQ-04: emit Pinball loss, coverage, false alarms, economic contingency cost; AC-04: quantify uncertainty, capacity and negative scenarios, not only means.
- NFR-01: deterministic replay with config/data hashes; AC-05: repeat identical synthetic run, check Shift release forward illegally and require rejection; holiday lag; placebo unrelated cash categories.
- NFR-02: fail closed on unauthorized rights/data and action; AC-06: no restricted data in artifacts and no unapproved actions.

Non-goals: live orders, legal certification, empirical claims from public proxies, or automated production approval.
