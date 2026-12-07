# WORKFLOW — B11 — Euro-Area Signed Wage Agreement Coverage and Services Inflation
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
Domain inputs: wage tracker release vintage, coverage, smoothed/unsmoothed wages, HICP flash/final, productivity, country; timestamp control: After tracker public release, forecast future HICP; separate flash/final and freeze vintage; horizon coverage not realized wage data.. Hypothesis: Coverage-weighted signed-wage signals improve six-month services inflation MAE by 10% over autoregression and lagged wages.. Baseline AR services inflation plus lagged wages; candidate Coverage-weighted hierarchical distributed lag. Stress Coverage endogeneity, overlapping wage horizons and energy/tax effects.; fixture later agreement backfilled into old vintage; low coverage at far horizon; metrics MAE pp, interval coverage, country holdout stability. Go only if ≥10% lower MAE vs both baselines; ≥80% empirical coverage for 90% interval; no one-country dependence. Retain failed runs. Human authorization is mandatory; no automatic downstream action.
