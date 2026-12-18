# Workflow — Tiered Securities-Loan Fee Schedule Marginal Economics
**QMG-20261218-10 | A — Securities finance | US/EU lending | draft design, not implemented**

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

Inputs: schedule,scope,volume units,tiers,rule type,effective version,balances; freeze before allocation; final realized volumes only outcome. Comparator: flat mean fee. Candidate: piecewise fee ledger and allocation. Evaluate marginal contribution and exact reconciliation; boundary, all-volume drop, overlap. Gate: Improve modeled net contribution 5%, detect all seeded boundary errors.. Stress hypothetical structures; scope and legal approval critical. On unavailable rights or required fields return BLOCKED. Only reviewed synthetic/public claims may leave environment.
