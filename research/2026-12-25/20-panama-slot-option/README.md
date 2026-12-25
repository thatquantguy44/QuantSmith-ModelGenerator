# 20 — Panama Canal advance-slot option and freight exposure

Category: B — Domestic/global quant | Geography: Global shipping and commodities

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Priority: 88/100 (editorial assessment of decision relevance, tractability and distinctness). Difficulty: high; production feasibility conditional on evidence, synthetic prototype feasible.

## Problem and value
Advance booking rights may reduce expensive queue exposure; compare reservation premium with uncertain wait or alternate routing.

## Falsifiable hypothesis
Candidate exceeds baseline under the following preregistered gate: 10% lower simulated voyage cost at equal deadline performance; validate wait quantiles. Null: no improvement or hard constraint breach.

## Mathematical design
min_a E[p_a + k T_a + fuel_a + penalty_a] subject a in eligible booking/wait/reroute choices; p reservation fee, k daily vessel cost, T elapsed days, fuel/penalty USD; respect draft and arrival windows.

## Methods
Baseline: always regular booking or wait. Candidate: scenario discrete-choice cost model. Advanced: stochastic queue model with capacity and option value.

## Data and timing
Canal program announcements, booking availability, vessel classes, water restrictions, historical voyage and freight quotes. Decision: at booking decision; only published slot availability, not future realized waits. Principal risk: hindsight auction award, selection of completed voyages, route eligibility.

## Economics
Illustrative only: 24-month all-in project budget $145k; annual benefit $70k, driven by 400 eligible voyages × $175 modeled net; delay 8 months. Net undiscounted ROI = (annual benefit × (24-delay)/12 − budget)/budget = -35.6%. At 50% realization: -67.8%; zero benefit: −100%; break-even annual benefit $108.8k. Assume benefits net of marginal spread/impact/fees or review labor as applicable; budget includes build, data and upkeep. No measured return or capacity; overlapping benefits cannot be summed.

## Publication contribution
transport capacity reservation option value and commodity freight exposure; academic originality unproven. Archive distinction: port connectivity and rail congestion: advance slot option decision.

## Evidence
1. Public first: https://pancanal.com/en/panama-canal-announces-second-auction-round-for-lotsa-panamax-pilot-program/ — Canal authority describes advance slot packages and separate regular reservation/auction channels; bid-level data not established. Page located 2026-12-25; historical data and redistribution terms not audited.
2. Licensed if necessary: licensed freight rates, voyage data and auction premiums; access, price and usage rights unconfirmed, do not download without approval.
3. Permissioned only: approved vessel scheduling economics; no proprietary data in repo; no such records included in this public package. Synthetic fixtures precede any access.
