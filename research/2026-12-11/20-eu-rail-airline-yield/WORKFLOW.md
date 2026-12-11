# WORKFLOW — EU Rail Entry and Airline Route Yield Substitution
```mermaid
flowchart LR
 A[Approved sources] --> B[Availability gate]
 B --> C[Baseline]
 C --> D[Candidate]
 D --> E[Matched holdout]
 E --> F{Acceptance gate}
 F -->|Pass| G[Human shadow review]
 F -->|Fail| H[Negative result]
```
Domain inputs: corridor × month: actual service entry, journey time, passenger counts, historical fares/capacity, fuel, operator exposures. Clock: At confirmed public entry or timetable publication for prospective forecasting; use as-known dates and releases. Baseline: Seasonal route demand/fuel regression; candidate: Staggered cohort event study and exposure-weighted panel. Stress: Rail service endogenous to demand, pandemic breaks, fare datasets and itinerary mix incomplete; public annual report lagged.. Acceptance: Yield MAE, pretrend/placebo checks, ≥10% MAE improvement; no causal claim if identification fails.. On missing license or uncertain evidence block rather than fill with a proxy. Archive run manifest and claim ledger. No live execution.
