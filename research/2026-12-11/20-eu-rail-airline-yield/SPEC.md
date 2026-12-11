# SPEC — EU Rail Entry and Airline Route Yield Substitution
ID QMG-20261211-20; B — Domestic/global quant; European short-haul passenger transport equities; status draft.
## Decision and falsification
Rail competition can reduce airline pricing power on substitutable corridors, beyond fuel or broad travel demand.
H1: First-service-date rail entry improves route-level airline yield forecasts by 10% over seasonal demand and fuel baselines.
H0: Seasonal route demand/fuel regression is not materially worse at comparable opportunity, cost and risk.
## Mathematical contract
Y_rt=α_r+δ_t+Σ_k β_k 1(t−T_r=k)+γZ_rt+ε; Y comparable fare/yield, T actual rail entry date, route/time effects; compare untreated/not-yet-treated routes.
## Inputs and clocks
corridor × month: actual service entry, journey time, passenger counts, historical fares/capacity, fuel, operator exposures. At confirmed public entry or timetable publication for prospective forecasting; use as-known dates and releases. Record observed_at, published_at, available_at, effective_at, source_id, version and license class; available_at must be no earlier than lawful actual receipt. Preserve missingness and corrections.
## Requirements and acceptance
- REQ-001: establish input grain, units and clock; AC-001 rejects future and invalid records.
- REQ-002: implement Seasonal route demand/fuel regression; AC-002 independent synthetic comparator with exact units and costs.
- REQ-003: implement Staggered cohort event study and exposure-weighted panel; AC-003 compares on matched holdout with preregistered scope.
- REQ-004: AC-004 Yield MAE, pretrend/placebo checks, ≥10% MAE improvement; no causal claim if identification fails.
- NFR-001: AC-005 reproducible configuration, event lineage and independent validation; fail closed on unknown permissions.
## Risks
Rail service endogenous to demand, pandemic breaks, fare datasets and itinerary mix incomplete; public annual report lagged.
## Economics
Illustrative only: total 24-month project cost $150k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $60k after 8 months. Lever: $50m illustrative equity risk budget × 12bp annual avoided forecast loss = $60k/year. Base ROI -46.7%, 50% benefit ROI -73.3%, zero benefit −100%; break-even annual benefit $112.5k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.
No execution, legal/tax determination or financial performance claim.
