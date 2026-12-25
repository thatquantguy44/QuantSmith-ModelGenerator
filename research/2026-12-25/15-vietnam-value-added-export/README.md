# 15 — Vietnam domestic value-added export exposure

Category: B — Domestic/global quant | Geography: Vietnam/Asian macro and equities

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Priority: 91/100 (editorial assessment of decision relevance, tractability and distinctness). Difficulty: high; production feasibility conditional on evidence, synthetic prototype feasible.

## Problem and value
Gross exports can overstate domestic income exposure when imported intermediates dominate production.

## Falsifiable hypothesis
Candidate exceeds baseline under the following preregistered gate: 10% lower industrial value-added growth MAE; sensitivity to stale weights. Null: no improvement or hard constraint breach.

## Mathematical design
DVA_t=sum_s e_st theta_s,v; e sector gross exports, theta latest then-known domestic value-added share in [0,1]; scenario intervals for stale theta; no firm-level inference from country shares.

## Methods
Baseline: gross export growth. Candidate: fixed-vintage value-added weighted export panel. Advanced: state-space bounds for changing input mix.

## Data and timing
OECD TiVA vintages, Vietnam sector exports and production, FX and issuer geography. Decision: after monthly exports with latest published TiVA only; quarterly output forecast. Principal risk: using newest TiVA historically, sector mapping changes, reexports misclassified.

## Economics
Illustrative only: 24-month all-in project budget $130k; annual benefit $70k, driven by $100m monitored regional exposure × 7 bp assumed net; delay 7 months. Net undiscounted ROI = (annual benefit × (24-delay)/12 − budget)/budget = -23.7%. At 50% realization: -61.9%; zero benefit: −100%; break-even annual benefit $91.8k. Assume benefits net of marginal spread/impact/fees or review labor as applicable; budget includes build, data and upkeep. No measured return or capacity; overlapping benefits cannot be summed.

## Publication contribution
vintage-aware domestic value added in export signals; academic originality unproven. Archive distinction: trade network shocks and Mexico nearshoring: gross-to-domestic-income distinction.

## Evidence
1. Public first: https://www.oecd.org/en/topics/sub-issues/trade-in-value-added.html — OECD TiVA estimates value added using inter-country input-output tables; releases are not real-time. Page located 2026-12-25; historical data and redistribution terms not audited.
2. Licensed if necessary: licensed sector trade and equity history; access, price and usage rights unconfirmed, do not download without approval.
3. Permissioned only: approved issuer mapping if used, no private records; no such records included in this public package. Synthetic fixtures precede any access.
