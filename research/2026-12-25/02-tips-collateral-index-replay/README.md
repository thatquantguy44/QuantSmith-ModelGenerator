# 02 — TIPS collateral index-ratio convention replay

Category: A — Securities finance | Geography: US Treasury collateral

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Priority: 95/100 (editorial assessment of decision relevance, tractability and distinctness). Difficulty: low-medium; production feasibility conditional on evidence, synthetic prototype feasible.

## Problem and value
Inflation-adjusted principal may be applied twice or omitted when marking repo collateral; prevent false coverage calls.

## Falsifiable hypothesis
Candidate exceeds baseline under the following preregistered gate: 100% seeded ratio errors; 25% fewer adjudicated false alerts; cent reconciliation. Null: no improvement or hard constraint breach.

## Mathematical design
V=q I (P+AI)/100 × (1-h); q original par, I published index ratio, P and AI unadjusted price and accrual per 100, h approved haircut. Reject adjusted inputs or unsupported convention; sum V>=required coverage.

## Methods
Baseline: nominal face value mark. Candidate: typed decimal TIPS valuation adapter. Advanced: independent dual calculation with interval marks.

## Data and timing
CUSIP, ratio schedule/vintage, clean price, accrual convention, haircut, independent reference mark. Decision: before margin calculation; known future ratio only if already published. Principal risk: retroactive ratios, price already adjusted, maturity floor incorrectly applied before redemption.

## Economics
Illustrative only: 24-month all-in project budget $95k; annual benefit $120k, driven by 800 avoided reviews × $150 net; delay 4 months. Net undiscounted ROI = (annual benefit × (24-delay)/12 − budget)/budget = 110.5%. At 50% realization: 5.3%; zero benefit: −100%; break-even annual benefit $57.0k. Assume benefits net of marginal spread/impact/fees or review labor as applicable; budget includes build, data and upkeep. No measured return or capacity; overlapping benefits cannot be summed.

## Publication contribution
reproducible inflation-linked collateral convention testing; academic originality unproven. Archive distinction: ex-coupon and MBS factor: index-ratio semantics rather than coupon detach or amortization.

## Evidence
1. Public first: https://fiscaldata.treasury.gov/datasets/tips-cpi-data/reference-cpi-numbers-and-daily-index-ratios-summary-table — Treasury publishes TIPS reference CPI and index ratios; no executable marks. Page located 2026-12-25; historical data and redistribution terms not audited.
2. Licensed if necessary: licensed clean/dirty prices and security master; access, price and usage rights unconfirmed, do not download without approval.
3. Permissioned only: approved collateral marks and contractual haircut basis; no such records included in this public package. Synthetic fixtures precede any access.
