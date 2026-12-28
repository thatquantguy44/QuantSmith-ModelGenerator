# 08 — Repo partial unwind lot selection and remaining economics

Category: A — Securities Finance | Priority 89/100 | US and European bilateral repo

## Problem and decision
A partial reduction of fungible collateral financing can close economically distinct original lots; quantify cost only where allocation is contractually elective.

## Preregistered hypothesis and falsification
Candidate outperforms credible baseline on independent eligible holdout only if: 5% lower modeled unwind economic cost; zero lot over-closure or unauthorized matching. Otherwise fail or inconclusive for insufficient support. Business value: $400m annual eligible unwinds x 2 bp net (hypothetical).

## Mathematical design
min sum_j x_j (k_j + PV_j); sum x_j=Q; 0<=x_j<=q_j; x_j lot quantity closed, q_j open quantity, k_j authorized unwind fee, PV_j signed difference in remaining financing cost versus replacement on common horizon. Fixed allocation if agreement requires it; no unauthorized netting.

## Methods
Baseline: FIFO within approved eligible lots. Suggested candidate: Lot-level linear or integer cost allocation. Advanced challenger: Rolling stochastic lot selection with replacement rates and inventory restrictions.

## Data and timing
Public: Public repo and security metadata only; no partial-close confirmations.
Licensed: Executable replacement rates and security marks.
Permissioned: Original lot IDs, authorized unwind rules, accrued fees and settlement evidence.
Decision clock: Before authorized unwind acceptance with then-open balances; confirm actual closure after execution.
Leakage/survivorship: Latest balance overwrite, comparing unequal maturities, or treating booked closure as settled.
- https://www.financialresearch.gov/short-term-funding-monitor/datasets/repo/ — public source page checked 2026-12-28; access does not imply redistribution rights.
- https://fiscaldata.treasury.gov/datasets/treasury-securities-auctions-data/auctions — public source page checked 2026-12-28; access does not imply redistribution rights.

## Economics and feasibility
All values USD thousands, assumptions only: 24-month build/data/maintenance cost 110; annual benefit 80 net of incremental execution frictions, launch delay 5 months; driver $400m annual eligible unwinds x 2 bp net. Undiscounted ROI = (B*(24-d)/12-C)/C = +15.2%; at 50% benefit -42.4%; zero benefit -100%; break-even annual benefit 69.5k. Capacity and value are not demonstrated; estimate spreads, fees, market impact, opportunity cost and adoption before approval.
Difficulty/production: Medium; synthetic high, live conditional. Publication potential: Economic importance of lot identity in secured funding; originality unverified. Novelty: Unlike term break-fee valuation and repo end-date netting: existing partial close allocation.

## Status
Design only; empirical work, access, rights review and runtime implementation BLOCKED. No actual trading, measured savings or deployment.
