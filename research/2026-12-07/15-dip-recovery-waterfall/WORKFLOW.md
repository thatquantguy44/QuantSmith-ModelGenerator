# WORKFLOW — B15 — US Chapter 11 DIP Priority and Recovery Waterfall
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
Domain inputs: case docket, motion/order date, DIP amount/priority, claims, asset scenario, confirmed plan and distributions; timestamp control: Only orders/documents publicly available by valuation date; distinguish motion from granted order; labels mature after actual distribution.. Hypothesis: Court-order-aware priority waterfalls reduce held-out unsecured recovery MAE by 10% versus leverage-only estimates.. Baseline Leverage and industry median recovery; candidate Evidence-extracted legal-priority waterfall and scenario bounds. Stress RECAP coverage selection; recoveries delayed; legal interpretation requires specialist.; fixture motion denied, same-rank pro rata, sealed document absent; metrics recovery MAE pp, interval coverage, extraction precision. Go only if ≥10% lower MAE, ≥98% priority extraction precision on adjudicated sample; no inferred missing order. Retain failed runs. Human authorization is mandatory; no automatic downstream action.
