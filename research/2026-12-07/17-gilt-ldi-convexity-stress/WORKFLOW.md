# WORKFLOW — B17 — UK Gilt LDI Nonlinear Duration-Liquidity Feedback
```mermaid
flowchart LR
 A[Rights and source] --> B[As-of validation]
 B --> C[Domain fixture]
 C --> D[Matched baseline]
 D --> E[Candidate]
 E --> F[Holdout and costs]
 F --> G{Gate met?}
 G -->|No| H[Negative or blocked]
 G -->|Yes| I[Human shadow review]
```
Domain inputs: nominal/real gilt curves, swap DV01 proxies, stress buffer scenarios, market depth and historical liquidity; timestamp control: BoE curves only after published following-day update; no use of same-day future public curve; stress scenarios use as-of exposures.. Hypothesis: Liquidity-triggered convex feedback improves held-out gilt curve stress-tail calibration over duration-only stress.. Baseline Linear duration shock with fixed liquidity cost; candidate Piecewise threshold feedback simulation. Stress Public curves do not reveal actual LDI leverage; microdata access required to validate causality.; fixture negative cash, illiquid sale cap, nonconvergent feedback; metrics tail exceedance calibration, stress yield error, sensitivity. Go only if ≥10% lower holdout stress quantile loss; no calibration exclusively on 2022; bounded results under shocks. Retain failed runs. Human authorization is mandatory; no automatic downstream action.
