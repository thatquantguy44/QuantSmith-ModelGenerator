# Workflow — German Unfilled Order Coverage and Industrial Revenue
**QMG-20261218-12 | B — Domestic/global quantitative research | Germany/EU industrial equities | draft design, not implemented**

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

Inputs: sector,month,release,backlog,turnover,orders,price adjustment,vintage; join release time to next session; prior issuer exposures. Comparator: lagged orders and production. Candidate: mixed-frequency distributed lag. Evaluate MAE, sector holdout; incompatible units and future revisions. Gate: Improve next-quarter revenue-growth MAE 10% beyond new orders and production.. Stress indices not additive; residual is not observed cancellations. On unavailable rights or required fields return BLOCKED. Only reviewed synthetic/public claims may leave environment.
