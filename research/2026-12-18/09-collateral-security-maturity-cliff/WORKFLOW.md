# Workflow — Collateral Security Maturity Coverage Cliff
**QMG-20261218-09 | A — Securities finance | US Treasury collateral | draft design, not implemented**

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

Inputs: CUSIP,maturity,coupon,lot,pledge,coverage,lead time; issue terms known before planning; no unsettled proceeds counted. Comparator: replace on maturity day. Candidate: time-expanded LP ladder. Evaluate shortfall ES, cost; holiday maturity and pending proceeds. Gate: Reduce peak coverage-shortfall ES 10% without larger carrying budget.. Stress public Treasury stock not pledged inventory; contract rights differ. On unavailable rights or required fields return BLOCKED. Only reviewed synthetic/public claims may leave environment.
