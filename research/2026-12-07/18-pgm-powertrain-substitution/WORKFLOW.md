# WORKFLOW — B18 — South African PGM Powertrain-Mix Demand and Relative Margin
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
Domain inputs: IEA sales by powertrain, USGS supply, loadings ranges, producer volumes/cost, prices and FX; timestamp control: Use only observed historical EV data released at t; projections explicit scenario, never actual; annual report release vintages.. Hypothesis: Powertrain-weighted PGM demand scenarios improve annual producer margin forecasts by 10% vs aggregate auto sales and metal prices.. Baseline Aggregate car sales and trailing PGM prices; candidate Physical demand accounting with scenario ranges. Stress Unknown catalyst loadings and recycled supply; metal prices endogenous.; fixture EV projection misclassified as realized; zero tailpipe catalyst for BEV but other uses separate; metrics margin MAE, demand interval coverage, sensitivity. Go only if ≥10% lower margin MAE; rank stability across loading bounds; if not, publish scenario only. Retain failed runs. Human authorization is mandatory; no automatic downstream action.
