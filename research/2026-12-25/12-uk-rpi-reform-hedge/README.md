# 12 — UK RPI reform liability hedge basis

Category: B — Domestic/global quant | Geography: UK rates and inflation derivatives

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Priority: 95/100 (editorial assessment of decision relevance, tractability and distinctness). Difficulty: high; production feasibility conditional on evidence, synthetic prototype feasible.

## Problem and value
Different liability indexation clauses can transmit the 2030 RPI methodology change differently; quantify hedge error rather than treating all inflation exposure alike.

## Falsifiable hypothesis
Candidate exceeds baseline under the following preregistered gate: 10% lower scenario hedge RMSE at same cost and liquidity; stress across reform basis paths. Null: no improvement or hard constraint breach.

## Mathematical design
min_w sum_s p_s(L_s-H_s w)^2+sum c_j|w_j|; L liability cash flow under clause-specific inflation paths, H gilt/swap payoff matrix, w positions; duration, collateral and approved gross limits.

## Methods
Baseline: single RPI duration hedge. Candidate: scenario cash-flow matched quadratic optimizer. Advanced: robust reform-basis and inflation regime optimization.

## Data and timing
DMO index-linked cash flows, ONS RPI/CPIH releases, liability index definition, reform announcement history, hedge quotes. Decision: after policy releases, monthly before hedge rebalance; only then-known reform assumptions. Principal risk: known future realized RPI, mixing lag conventions, liability caps/floors omitted.

## Economics
Illustrative only: 24-month all-in project budget $150k; annual benefit $90k, driven by $300m eligible hedge exposure × 3 bp assumed net; delay 7 months. Net undiscounted ROI = (annual benefit × (24-delay)/12 − budget)/budget = -15.0%. At 50% realization: -57.5%; zero benefit: −100%; break-even annual benefit $105.9k. Assume benefits net of marginal spread/impact/fees or review labor as applicable; budget includes build, data and upkeep. No measured return or capacity; overlapping benefits cannot be summed.

## Publication contribution
index methodology change and liability basis hedging; academic originality unproven. Archive distinction: TIPS indexation and corporate pensions: reform-related UK index mismatch.

## Evidence
1. Public first: https://www.ons.gov.uk/economy/inflationandpriceindices/methodologies/consumerpricesindicestechnicalguidance — ONS describes proposed February 2030 methodology change; no claim about market pricing. Page located 2026-12-25; historical data and redistribution terms not audited.
   Additional background: https://dmo.gov.uk/responsibilities/gilt-market/about-gilts/ — methodology/background only, not evidence of efficacy.
2. Licensed if necessary: licensed gilt and inflation swap quotes; access, price and usage rights unconfirmed, do not download without approval.
3. Permissioned only: approved liability clauses and hedge constraints; no such records included in this public package. Synthetic fixtures precede any access.
