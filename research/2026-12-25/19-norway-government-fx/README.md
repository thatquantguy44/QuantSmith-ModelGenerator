# 19 — Norway petroleum fiscal FX conversion and NOK hedging

Category: B — Domestic/global quant | Geography: Norway FX/global macro

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Priority: 89/100 (editorial assessment of decision relevance, tractability and distinctness). Difficulty: medium; production feasibility conditional on evidence, synthetic prototype feasible.

## Problem and value
Preannounced government FX conversions may influence liquidity independently of oil prices; test conditional hedge timing.

## Falsifiable hypothesis
Candidate exceeds baseline under the following preregistered gate: 10% lower next-week hedge RMSE net spread; no attribution to intervention without identification. Null: no improvement or hard constraint breach.

## Mathematical design
r_NOK,t+h=alpha+beta (F_t-E_{t-1}F_t)/ADV_t+gamma X_t+e; F signed announced daily conversion, ADV matched market turnover or omit normalization, X oil, rates, broad USD; use actual quote times.

## Methods
Baseline: oil/rates/FX autoregression. Candidate: announcement surprise regression. Advanced: state-dependent local projections with placebo dates.

## Data and timing
Norges Bank monthly announcements and historical daily conversion schedule, FX quotes, oil and rates. Decision: at 10:00 Oslo last business day announcement or later; next eligible execution window. Principal risk: using next-month announcement early, sign inversion, inferred actual intraday order timing.

## Economics
Illustrative only: 24-month all-in project budget $100k; annual benefit $70k, driven by $100m annual hedge turnover × 7 bp net; delay 5 months. Net undiscounted ROI = (annual benefit × (24-delay)/12 − budget)/budget = 10.8%. At 50% realization: -44.6%; zero benefit: −100%; break-even annual benefit $63.2k. Assume benefits net of marginal spread/impact/fees or review labor as applicable; budget includes build, data and upkeep. No measured return or capacity; overlapping benefits cannot be summed.

## Publication contribution
predictable fiscal FX flow versus surprise; academic originality unproven. Archive distinction: Japan flow and FX intervention: scheduled fiscal conversion, not intervention.

## Evidence
1. Public first: https://www.norges-bank.no/en/topics/Statistics/foreign-exchange-transactions-daily/ — Norges Bank publishes government FX transaction schedules; these are distinct from monetary policy. Page located 2026-12-25; historical data and redistribution terms not audited.
   Additional background: https://www.norges-bank.no/en/topics/liquidity-and-markets/faq-exchange-transactions/ — methodology/background only, not evidence of efficacy.
2. Licensed if necessary: licensed FX executable quotes and turnover; access, price and usage rights unconfirmed, do not download without approval.
3. Permissioned only: approved hedge timings and costs; no such records included in this public package. Synthetic fixtures precede any access.
