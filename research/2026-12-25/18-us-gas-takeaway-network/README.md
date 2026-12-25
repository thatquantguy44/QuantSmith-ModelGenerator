# 18 — US gas takeaway network binding capacity

Category: B — Domestic/global quant | Geography: US commodities

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Priority: 92/100 (editorial assessment of decision relevance, tractability and distinctness). Difficulty: high; production feasibility conditional on evidence, synthetic prototype feasible.

## Problem and value
Pipeline nameplate or announced capacity may not equal usable takeaway; explain location basis using bottleneck rather than aggregate production.

## Falsifiable hypothesis
Candidate exceeds baseline under the following preregistered gate: 10% lower basis MAE; mass balance and capacity constraints always pass. Null: no improvement or hard constraint breach.

## Mathematical design
min_f sum_e c_e f_e + sum_n p_n u_n; flow conservation A f+s+u=d, 0<=f_e<=K_e effective capacity, u>=0 unmet demand; dual node price gap proxy, not executable quote.

## Methods
Baseline: production and seasonal price history. Candidate: min-cost network flow plus residual regression. Advanced: stochastic congestion and outage scenarios.

## Data and timing
EIA pipeline vintages, in-service dates, production, demand, regional prices, outage and firm capacity where licensed. Decision: daily/weekly after published operational status; forecast next-week Waha basis. Principal risk: future project status, double-counted parallel segments, contractual capacity unknown.

## Economics
Illustrative only: 24-month all-in project budget $150k; annual benefit $80k, driven by $200m equivalent monitored commodity exposure × 4 bp net; delay 7 months. Net undiscounted ROI = (annual benefit × (24-delay)/12 − budget)/budget = -24.4%. At 50% realization: -62.2%; zero benefit: −100%; break-even annual benefit $105.9k. Assume benefits net of marginal spread/impact/fees or review labor as applicable; budget includes build, data and upkeep. No measured return or capacity; overlapping benefits cannot be summed.

## Publication contribution
physical bottleneck dual prices and regional basis; academic originality unproven. Archive distinction: European gas deliverability and propane: US directed takeaway network.

## Evidence
1. Public first: https://www.eia.gov/naturalgas/index.php — EIA provides pipeline projects, capacity and gas data; actual operational availability needs verification. Page located 2026-12-25; historical data and redistribution terms not audited.
2. Licensed if necessary: licensed nominations, outage history and basis quotes; access, price and usage rights unconfirmed, do not download without approval.
3. Permissioned only: approved transportation constraints for execution; no such records included in this public package. Synthetic fixtures precede any access.
