# 06 — Callable bond collateral early-redemption risk

Category: A — Securities finance | Geography: US/Asian corporate repo collateral

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Priority: 91/100 (editorial assessment of decision relevance, tractability and distinctness). Difficulty: high; production feasibility conditional on evidence, synthetic prototype feasible.

## Problem and value
Contractual final maturity can overstate collateral life when issuer calls are possible; plan replacement before confirmed redemption.

## Falsifiable hypothesis
Candidate exceeds baseline under the following preregistered gate: 10% lower simulated coverage-shortfall expected shortfall at equal carry; no seeded breaches. Null: no improvement or hard constraint breach.

## Mathematical design
min_x sum_s p_s [k_s x_s + penalty max(0,R-V_s)] + carry(x); V_s surviving eligible collateral after scenario call, R coverage, x authorized replacement schedule; never count unconfirmed cash as collateral.

## Methods
Baseline: final maturity only. Candidate: discrete-time call hazard plus scenario buffer. Advanced: robust survival-driven replacement optimization.

## Data and timing
call schedules, notice timestamps, bond prices, eligible inventory, scenario issuer call probability. Decision: daily before collateral decision; confirmed calls only after notice. Principal risk: using actual call date early, survivor-only bond master, confusion of notice and redemption.

## Economics
Illustrative only: 24-month all-in project budget $150k; annual benefit $80k, driven by $400m eligible callable collateral × 2 bp assumed net; delay 7 months. Net undiscounted ROI = (annual benefit × (24-delay)/12 − budget)/budget = -24.4%. At 50% realization: -62.2%; zero benefit: −100%; break-even annual benefit $105.9k. Assume benefits net of marginal spread/impact/fees or review labor as applicable; budget includes build, data and upkeep. No measured return or capacity; overlapping benefits cannot be summed.

## Publication contribution
optional corporate redemption in secured funding; academic originality unproven. Archive distinction: maturity cliff: stochastic issuer call rather than contractual maturity.

## Evidence
1. Public first: https://www.sgx.com/company_announcements — SGX provides public issuer announcements; historical call schedule coverage is unverified. Page located 2026-12-25; historical data and redistribution terms not audited.
2. Licensed if necessary: licensed bond terms, prices and call notices; access, price and usage rights unconfirmed, do not download without approval.
3. Permissioned only: approved collateral agreements and inventory; no such records included in this public package. Synthetic fixtures precede any access.
