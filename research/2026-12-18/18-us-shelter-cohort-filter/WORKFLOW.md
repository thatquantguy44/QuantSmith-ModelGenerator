# Workflow — US Continuing-Lease Shelter Inflation Cohort Filter
**QMG-20261218-18 | B — Domestic/global quantitative research | US inflation and rates | draft design, not implemented**

```mermaid
flowchart TD
 A[Authorized sources] --> B[As-of schema and fixtures]
 B --> C[Costed baseline]
 C --> D[Candidate and ablation]
 D --> E[Paired holdout]
 E --> F{Pass constraints and gate?}
 F -->|No| G[Negative or blocked result]
 F -->|Yes| H[Independent review and shadow]
```

Inputs: reference month,first release,CPI rent/OER,proxy vintage; monthly decisions after release; freeze lag weights before holdout. Comparator: AR(3) and raw new-rent proxy. Candidate: nonnegative distributed lag. Evaluate six-month RMSE, coverage; release delay and regime breaks. Gate: Reduce six-month shelter forecast RMSE 10% versus AR and raw new-rent proxy.. Stress new renters not continuing renters; seasonal adjustment revisions. On unavailable rights or required fields return BLOCKED. Only reviewed synthetic/public claims may leave environment.
