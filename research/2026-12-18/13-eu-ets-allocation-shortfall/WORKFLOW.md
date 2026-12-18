# Workflow — EU ETS Free Allocation Shortfall and Industrial Margin
**QMG-20261218-13 | B — Domestic/global quantitative research | EU industrial equities/credit | draft design, not implemented**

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

Inputs: installation,operator,parent vintage,verified emissions,allocation,publication date,price; freeze ownership and released amounts. Comparator: gross emissions × carbon price. Candidate: exposure intervals and panel. Evaluate margin MAE, mapping precision, coverage; operator sale and delay. Gate: Improve next-year EBITDA margin MAE 10% versus gross emissions, ≥98% operator-parent precision.. Stress registry not hedge or allowance bank data; no forced zero inventories. On unavailable rights or required fields return BLOCKED. Only reviewed synthetic/public claims may leave environment.
