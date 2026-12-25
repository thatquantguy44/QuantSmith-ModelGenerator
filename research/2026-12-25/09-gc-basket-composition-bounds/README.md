# 09 — General-collateral basket latent composition bounds

Category: A — Securities finance | Geography: European sovereign GC repo

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Priority: 88/100 (editorial assessment of decision relevance, tractability and distinctness). Difficulty: medium-high; production feasibility conditional on evidence, synthetic prototype feasible.

## Problem and value
A basket rate does not reveal actual delivered security composition; quantify possible collateral risk instead of assuming representative bonds.

## Falsifiable hypothesis
Candidate exceeds baseline under the following preregistered gate: 90%+ interval coverage on labeled holdout and 10% better interval score than broad simplex; abstain if no coverage evidence. Null: no improvement or hard constraint breach.

## Mathematical design
min/max sum_i w_i d_i subject w_i>=0, sum w=1, w_i<=cap_i if verified, i in approved basket; d_i duration or stressed loss per unit; absent caps use broad simplex.

## Methods
Baseline: equal-weight basket duration. Candidate: linear-program exposure bounds. Advanced: distributionally robust moment-constrained bounds.

## Data and timing
versioned basket eligibility, public sovereign terms, yields, verified concentration caps, aggregate basket volume. Decision: at basket quote or stress review; use effective published basket rules. Principal risk: assuming rates identify allocations, current eligibility applied retrospectively.

## Economics
Illustrative only: 24-month all-in project budget $120k; annual benefit $60k, driven by 500 risk reviews × $120 net; delay 6 months. Net undiscounted ROI = (annual benefit × (24-delay)/12 − budget)/budget = -25.0%. At 50% realization: -62.5%; zero benefit: −100%; break-even annual benefit $80.0k. Assume benefits net of marginal spread/impact/fees or review labor as applicable; budget includes build, data and upkeep. No measured return or capacity; overlapping benefits cannot be summed.

## Publication contribution
identification limits of basket-level observations; academic originality unproven. Archive distinction: repo fragmentation and ETF look-through: unknown GC delivered composition, not observed holdings.

## Evidence
1. Public first: https://www.icmagroup.org/market-practice-and-regulatory-policy/repo-and-collateral-markets/icma-ercc-publications/frequently-asked-questions-on-repo/8-what-is-general-collateral-gc/ — ICMA describes GC baskets and delivery choice; public rate not a holdings disclosure. Page located 2026-12-25; historical data and redistribution terms not audited.
2. Licensed if necessary: licensed historical basket terms and prices; access, price and usage rights unconfirmed, do not download without approval.
3. Permissioned only: approved realized collateral allocation for evaluation; no such records included in this public package. Synthetic fixtures precede any access.
