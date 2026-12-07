# WORKFLOW — B14 — China RMB Fixing Surprise and Offshore Hedge Basis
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
Domain inputs: official central parity, prior CNY close, basket currencies, CNH/CNY quotes, forward points, holidays; timestamp control: Expectation frozen before fixing; trading decision only after actual publication and executable offshore quote; align local clocks.. Hypothesis: A pre-fix expected-parity residual improves one-day CNH hedge-error MAE by 10% over prior-close basis.. Baseline Prior-close basis and fixed hedge; candidate Release-aligned residual + error-correction hedge. Stress Fixing formation may change and offshore/onshore access differs; no claim of intervention.; fixture holiday mismatch, inverted quote sign, revised expectation; metrics hedge RMSE, cost-adjusted tracking error, tail loss. Go only if ≥10% lower hedge RMSE and no worse 95% ES at same cost; no CNY access assumption. Retain failed runs. Human authorization is mandatory; no automatic downstream action.
