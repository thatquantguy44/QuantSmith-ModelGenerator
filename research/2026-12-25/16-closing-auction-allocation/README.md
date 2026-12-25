# 16 — US closing auction imbalance-aware execution allocation

Category: B — Domestic/global quant | Geography: US equities microstructure

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Priority: 90/100 (editorial assessment of decision relevance, tractability and distinctness). Difficulty: high; production feasibility conditional on evidence, synthetic prototype feasible.

## Problem and value
For an order with a closing-price benchmark, waiting for auction may reduce or increase slippage; quantify execution uncertainty.

## Falsifiable hypothesis
Candidate exceeds baseline under the following preregistered gate: 5% lower all-in implementation shortfall; fill noninferiority within 2pp, no cutoff breaches. Null: no improvement or hard constraint breach.

## Mathematical design
min_x E[C_pre(Q-x)+C_cross(x)+k unfilled] + lambda ES(loss); Q signed order size, x auction allocation same sign with |x|<=|Q|, participation and deadlines enforced; model impact and fill separately.

## Methods
Baseline: fixed percentage auction allocation. Candidate: constrained quantile impact model. Advanced: offline policy evaluation with conservative fill bounds.

## Data and timing
timestamped imbalance messages, quotes, closing auction prints, fees, eligible order outcomes. Decision: only messages known before venue-specific submission cutoff; no final cross price as feature. Principal risk: future imbalance updates, assuming own order has no impact, selection of filled orders.

## Economics
Illustrative only: 24-month all-in project budget $160k; annual benefit $100k, driven by $500m annual eligible executed notional × 2 bp net; delay 7 months. Net undiscounted ROI = (annual benefit × (24-delay)/12 − budget)/budget = -11.5%. At 50% realization: -55.7%; zero benefit: −100%; break-even annual benefit $112.9k. Assume benefits net of marginal spread/impact/fees or review labor as applicable; budget includes build, data and upkeep. No measured return or capacity; overlapping benefits cannot be summed.

## Publication contribution
closing auction execution and capacity uncertainty; academic originality unproven. Archive distinction: ADR opening price discovery: closing allocation decision rather than cross-list opening price.

## Evidence
1. Public first: https://www.nasdaqtrader.com/Trader.aspx?id=OpenClose — Nasdaq describes auction mechanics and subscription-only imbalance data. Page located 2026-12-25; historical data and redistribution terms not audited.
2. Licensed if necessary: licensed historical NOII and executable quotes; access, price and usage rights unconfirmed, do not download without approval.
3. Permissioned only: approved order-level outcomes and controls; no such records included in this public package. Synthetic fixtures precede any access.
