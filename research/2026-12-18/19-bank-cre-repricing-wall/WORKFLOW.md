# Workflow — US Bank CRE Repricing versus Maturity Wall
**QMG-20261218-19 | B — Domestic/global quantitative research | US regional bank credit | draft design, not implemented**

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

Inputs: bank,quarter,release,CRE class,disclosed reset/maturity,delinquency,macro; accepted filing only; failed/merged banks retained. Comparator: CRE/assets and historic delinquency. Candidate: interval stress features + logistic panel. Evaluate Brier, calibration, tail recall; missing maturities and failed banks. Gate: Improve four-quarter CRE delinquency Brier score 10% versus concentration/lagged delinquency.. Stress aggregate Call Reports lack loan terms/NOI; do not infer exact maturity. On unavailable rights or required fields return BLOCKED. Only reviewed synthetic/public claims may leave environment.
