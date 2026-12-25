# 14 — Singapore REIT lease-expiry rental reversion

Category: B — Domestic/global quant | Geography: Singapore real estate equities

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Priority: 93/100 (editorial assessment of decision relevance, tractability and distinctness). Difficulty: medium; production feasibility conditional on evidence, synthetic prototype feasible.

## Problem and value
Spot rents may not flow into REIT income until leases expire, with downtime and incentives altering economics.

## Falsifiable hypothesis
Candidate exceeds baseline under the following preregistered gate: 10% lower next-year NOI MAE; >=98% evidence mapping precision. Null: no improvement or hard constraint breach.

## Mathematical design
Delta NOI=sum_b A_b p_b (r_new,b-r_old,b)(1-d_b) - incentives - incremental expenses; A expiring area, p renewal/reletting probability, d downtime fraction, r annual rent per area; 0<=p,d<=1.

## Methods
Baseline: lagged NOI and current occupancy. Candidate: lease-cohort cash-flow bridge. Advanced: hierarchical competing-risk renewal and vacancy model.

## Data and timing
SGX quarterly lease expiry schedules, rent reversion, occupancy, property type and NOI. Decision: after issuer announcement; next four quarters forecast. Principal risk: weighted-average lease expiry not actual schedule, hindsight rent, disposed properties.

## Economics
Illustrative only: 24-month all-in project budget $120k; annual benefit $100k, driven by $200m monitored REIT exposure × 5 bp assumed net; delay 5 months. Net undiscounted ROI = (annual benefit × (24-delay)/12 − budget)/budget = 31.9%. At 50% realization: -34.0%; zero benefit: −100%; break-even annual benefit $75.8k. Assume benefits net of marginal spread/impact/fees or review labor as applicable; budget includes build, data and upkeep. No measured return or capacity; overlapping benefits cannot be summed.

## Publication contribution
lease cohort cash flow transmission; academic originality unproven. Archive distinction: Japan REIT refinancing: operating rent reset, not debt reset.

## Evidence
1. Public first: https://www.sgx.com/company_announcements — SGX announcement portal provides public issuer evidence; detailed comparable lease data not guaranteed. Page located 2026-12-25; historical data and redistribution terms not audited.
2. Licensed if necessary: licensed commercial rent and security price history; access, price and usage rights unconfirmed, do not download without approval.
3. Permissioned only: approved property-level evidence adjudication; no such records included in this public package. Synthetic fixtures precede any access.
