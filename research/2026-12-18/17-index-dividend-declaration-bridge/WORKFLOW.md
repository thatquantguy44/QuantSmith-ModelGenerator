# Workflow — Index Dividend Futures Declaration-to-Settlement Bridge
**QMG-20261218-17 | B — Domestic/global quantitative research | US index derivatives | draft design, not implemented**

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

Inputs: index members,divisor,declaration/ex-date,ordinary flag,contract calendar,quote; freeze announcement and membership as-of. Comparator: trailing seasonal dividend growth. Candidate: declared point bridge plus issuer hazard. Evaluate settlement MAE, hedge RMSE, ES; special dividend/rebalance. Gate: Reduce settlement forecast MAE 10% versus seasonal baseline, no increase in hedge ES.. Stress membership and executable history licensing; declared dividends can change. On unavailable rights or required fields return BLOCKED. Only reviewed synthetic/public claims may leave environment.
