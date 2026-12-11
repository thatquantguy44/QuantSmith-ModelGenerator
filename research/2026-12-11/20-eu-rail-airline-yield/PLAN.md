# PLAN — EU Rail Entry and Airline Route Yield Substitution
Proposed for European short-haul passenger transport equities. No implementation yet.
1. Adapter: corridor × month: actual service entry, journey time, passenger counts, historical fares/capacity, fuel, operator exposures; preserve original records and create immutable availability timestamp. At confirmed public entry or timetable publication for prospective forecasting; use as-known dates and releases.
2. Normalize identifiers, units and missing fields; reject clock or entitlement failures. Create synthetic fixture matching the stated grain.
3. Implement baseline Seasonal route demand/fuel regression and candidate Staggered cohort event study and exposure-weighted panel with identical feasible states and cost assumptions. Advanced alternative: Synthetic control with spillover sensitivity and issuer revenue mapping; only proceed if ablation warrants complexity.
4. Replay/evaluate on rolling chronological holdouts; stress Rail service endogenous to demand, pandemic breaks, fare datasets and itinerary mix incomplete; public annual report lagged.
5. Decision review: Yield MAE, pretrend/placebo checks, ≥10% MAE improvement; no causal claim if identification fails.
Proposed functions load_asof(cutoff), normalize(rows), baseline(state), candidate(state), compare(results). Use linearmodels,statsmodels,polars. Map source/clock→REQ-001; comparator→REQ-002; model→REQ-003; metrics→REQ-004; immutable provenance→NFR-001. Inference stays read-only; reviewer approves any later shadow integration.
