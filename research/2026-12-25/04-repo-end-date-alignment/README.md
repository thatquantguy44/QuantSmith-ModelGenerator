# 04 — Repo end-date alignment netting value

Category: A — Securities finance | Geography: US cleared Treasury repo

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Priority: 93/100 (editorial assessment of decision relevance, tractability and distinctness). Difficulty: high; production feasibility conditional on evidence, synthetic prototype feasible.

## Problem and value
At origination, alternative mutually acceptable maturities may produce different delivery netting value; price this benefit without altering executed contracts.

## Falsifiable hypothesis
Candidate exceeds baseline under the following preregistered gate: 5% lower modeled all-in costs with zero hard violations; match independent CCP obligation replay. Null: no improvement or hard constraint breach.

## Mathematical design
min_x sum_j c_j x_j + k sum_d |b_d+sum_j a_dj x_j|; x_j binary quote selection, sum x=1, a signed par by settlement date and security, b existing eligible net obligations, k movement cost; enforce cash ladder, legal netting sets and approved tenor.

## Methods
Baseline: lowest all-in quote without movement cost. Candidate: mixed-integer date-specific netting objective. Advanced: scenario MILP with uncertain future obligations.

## Data and timing
eligible quotes, signed settlement legs, clearing acceptance, maturity alternatives, cash needs and movement fees. Decision: at quote selection before execution; only accepted existing legs. Principal risk: future trades, assumed clearing acceptance, mismatched CUSIPs.

## Economics
Illustrative only: 24-month all-in project budget $150k; annual benefit $100k, driven by $500m eligible average notional × 2 bp annual net; delay 6 months. Net undiscounted ROI = (annual benefit × (24-delay)/12 − budget)/budget = 0.0%. At 50% realization: -50.0%; zero benefit: −100%; break-even annual benefit $100.0k. Assume benefits net of marginal spread/impact/fees or review labor as applicable; budget includes build, data and upkeep. No measured return or capacity; overlapping benefits cannot be summed.

## Publication contribution
end-date-aware execution cost optimization; academic originality unproven. Archive distinction: compression and coupon netting: prospective maturity choice, not existing trade restructuring.

## Evidence
1. Public first: https://www.dtcc.com/products-and-services/clearing-settlement-services/fixed-income-clearing-corporation-ficc/government-securities-division-gsd/full-direct-netting-membership — DTCC describes member netting and settlement; exact legal eligibility must be established separately. Page located 2026-12-25; historical data and redistribution terms not audited.
2. Licensed if necessary: licensed quote and fee history; access, price and usage rights unconfirmed, do not download without approval.
3. Permissioned only: approved prospective choices and cleared obligation messages; no such records included in this public package. Synthetic fixtures precede any access.
