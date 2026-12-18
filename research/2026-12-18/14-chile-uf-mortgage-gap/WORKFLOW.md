# Workflow — Chile UF Mortgage Indexation Asset-Liability Gap
**QMG-20261218-14 | B — Domestic/global quantitative research | Chile bank credit and CLP rates | draft design, not implemented**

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

Inputs: bank,quarter,UF asset/liability,announced daily path,NII,curve; use monthly schedule only after publication and filing as-of. Comparator: nominal rates and loan growth. Candidate: indexation-aware distributed lag. Evaluate NII MAE and stress calibration; unpublished UF schedule test. Gate: Improve next-quarter bank NII MAE 10% over nominal-rate model.. Stress hedges, repricing and accounting detail may be missing. On unavailable rights or required fields return BLOCKED. Only reviewed synthetic/public claims may leave environment.
