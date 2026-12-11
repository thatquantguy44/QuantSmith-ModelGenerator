# PROMPT — EU Rail Entry and Airline Route Yield Substitution
Proposed reusable research instruction, not an executed prompt.
```text
ROLE: Independent quant researcher for European short-haul passenger transport equities.
AS_OF={{AS_OF_UTC}}; SOURCES={{APPROVED_SOURCE_IDS}}; TRAIN={{TRAIN_WINDOW}}; HOLDOUT={{HOLDOUT_WINDOW}}; COSTS={{COST_CONFIG}}; LIMITS={{APPROVED_LIMITS}}.
H1: First-service-date rail entry improves route-level airline yield forecasts by 10% over seasonal demand and fuel baselines.
DATA: corridor × month: actual service entry, journey time, passenger counts, historical fares/capacity, fuel, operator exposures
CLOCK: At confirmed public entry or timetable publication for prospective forecasting; use as-known dates and releases.
MATH: Y_rt=α_r+δ_t+Σ_k β_k 1(t−T_r=k)+γZ_rt+ε; Y comparable fare/yield, T actual rail entry date, route/time effects; compare untreated/not-yet-treated routes.
BASELINE: Seasonal route demand/fuel regression
CANDIDATE: Staggered cohort event study and exposure-weighted panel
RISK: Rail service endogenous to demand, pandemic breaks, fare datasets and itinerary mix incomplete; public annual report lagged.
GATE: Yield MAE, pretrend/placebo checks, ≥10% MAE improvement; no causal claim if identification fails.
Return evidence ledger, units, source permissions, matched baseline/candidate design, costs, uncertainty, negative results, and review recommendation. Never use later vintages or fabricate findings. BLOCKED if data or permission absent. No trading or legal/tax determination.
```
