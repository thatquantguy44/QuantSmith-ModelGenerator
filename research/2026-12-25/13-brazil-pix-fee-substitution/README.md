# 13 — Brazil Pix payment substitution and bank fee income

Category: B — Domestic/global quant | Geography: Brazil financial equities

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Priority: 94/100 (editorial assessment of decision relevance, tractability and distinctness). Difficulty: medium; production feasibility conditional on evidence, synthetic prototype feasible.

## Problem and value
Payment volume growth need not translate into bank fee growth when free or low-fee instant payments displace paid transactions.

## Falsifiable hypothesis
Candidate exceeds baseline under the following preregistered gate: 10% lower fee-income MAE; causal language only with credible exogeneity and placebo tests. Null: no improvement or hard constraint breach.

## Mathematical design
fee_it=alpha_i+beta exposure_i0*PixShare_t+gamma X_it+e; exposure fixed pre-period, PixShare comparable transaction share, X rate, activity and bank mix; fees normalized by active customers where disclosed.

## Methods
Baseline: lagged fee growth and economic activity. Candidate: fixed-effects exposure panel. Advanced: staggered adoption/shift-share design with pretrends.

## Data and timing
BCB Pix transactions, traditional payment volume, bank fee segment filings, bank customer counts. Decision: monthly/quarterly after actual release, predict next-quarter comparable fee income. Principal risk: national totals assigned to firms, missing baseline payment categories, survivorship.

## Economics
Illustrative only: 24-month all-in project budget $115k; annual benefit $90k, driven by $150m monitored bank equity exposure × 6 bp assumed net; delay 5 months. Net undiscounted ROI = (annual benefit × (24-delay)/12 − budget)/budget = 23.9%. At 50% realization: -38.0%; zero benefit: −100%; break-even annual benefit $72.6k. Assume benefits net of marginal spread/impact/fees or review labor as applicable; budget includes build, data and upkeep. No measured return or capacity; overlapping benefits cannot be summed.

## Publication contribution
payment rail substitution and financial intermediation economics; academic originality unproven. Archive distinction: Brazil inflation and bank deposit beta: transaction-fee mechanism.

## Evidence
1. Public first: https://dadosabertos.bcb.gov.br/dataset/pix — BCB open-data portal lists Pix statistics under ODbL; do not redistribute data here. Page located 2026-12-25; historical data and redistribution terms not audited.
2. Licensed if necessary: licensed bank fundamentals and equity prices; access, price and usage rights unconfirmed, do not download without approval.
3. Permissioned only: approved segment mapping and adjudication; no such records included in this public package. Synthetic fixtures precede any access.
