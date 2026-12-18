# Workflow — Municipal Tax-Equivalent Crossover Curve
**QMG-20261218-16 | B — Domestic/global quantitative research | US munis/Treasuries | draft design, not implemented**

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

Inputs: CUSIP,trade time,yield convention,call schedule,tax status,curve,bid/ask; known terms and quotes only; no future corrections. Comparator: nominal muni/Treasury ratio. Candidate: matched key-rate/call-adjusted curve. Evaluate net yield error, tracking risk, turnover; AMT/taxable munis and call fixtures. Gate: Reduce cost-adjusted relative-value forecast error 10% vs nominal ratio.. Stress tax rates heterogeneous; public trades not executable quotes. On unavailable rights or required fields return BLOCKED. Only reviewed synthetic/public claims may leave environment.
