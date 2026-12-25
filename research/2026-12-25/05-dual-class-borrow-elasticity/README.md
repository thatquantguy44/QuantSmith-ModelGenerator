# 05 — Dual-class equity relative borrow scarcity

Category: A — Securities finance | Geography: US equity lending

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Priority: 92/100 (editorial assessment of decision relevance, tractability and distinctness). Difficulty: high; production feasibility conditional on evidence, synthetic prototype feasible.

## Problem and value
Economically related share classes are not necessarily deliverable substitutes; test whether relative borrow costs explain class price gaps.

## Falsifiable hypothesis
Candidate exceeds baseline under the following preregistered gate: 10% lower five-day gap MAE; sign stability in issuer holdout; no causal claim without exogenous supply. Null: no improvement or hard constraint breach.

## Mathematical design
g_it=log(P_A/P_B)-v_it; g_{t+5}=alpha+beta(f_A-f_B)_t+gamma X_t+e; v is predetermined rights/ratio adjustment, f annual fees, X liquidity and voting-event controls; no cross-class delivery unless authorized.

## Methods
Baseline: lagged rights-adjusted price gap and liquidity. Candidate: paired fixed-effects regression. Advanced: hierarchical panel with class-specific supply shocks.

## Data and timing
historical share classes, rights, prices, lending fees and short interest vintages. Decision: after recorded fee/price availability before next session. Principal risk: merger class conversion, current-only share class universe, short interest as borrow volume.

## Economics
Illustrative only: 24-month all-in project budget $140k; annual benefit $80k, driven by $100m eligible relative-value risk × 8 bp assumed net; delay 7 months. Net undiscounted ROI = (annual benefit × (24-delay)/12 − budget)/budget = -19.0%. At 50% realization: -59.5%; zero benefit: −100%; break-even annual benefit $98.8k. Assume benefits net of marginal spread/impact/fees or review labor as applicable; budget includes build, data and upkeep. No measured return or capacity; overlapping benefits cannot be summed.

## Publication contribution
paired share-class securities-lending microstructure; academic originality unproven. Archive distinction: borrow depth and short-interest decomposition: cross-class economic relationship.

## Evidence
1. Public first: https://syndication.finra.org/content/short-interest-what-it-what-it-not — FINRA distinguishes short interest from short sale volume; neither is a fee history. Page located 2026-12-25; historical data and redistribution terms not audited.
2. Licensed if necessary: licensed class-level borrow fees and quotes; access, price and usage rights unconfirmed, do not download without approval.
3. Permissioned only: approved historical locate outcomes for capacity only; no such records included in this public package. Synthetic fixtures precede any access.
