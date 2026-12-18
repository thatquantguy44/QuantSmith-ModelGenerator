# Workflow — Japanese Cross-Shareholding Unwind and Free-Float Supply
**QMG-20261218-15 | B — Domestic/global quantitative research | Japan equities | draft design, not implemented**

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

Inputs: issuer,holder,report,share count,classification,release,split; freeze ownership and listing universe at decision. Comparator: lagged turnover + announcement flag. Candidate: bitemporal ownership graph panel. Evaluate MAE, edge precision; merger/split/placebo. Gate: Improve next-quarter turnover MAE 10% beyond announcements, ≥98% verified edge precision.. Stress transfer/reclassification not necessarily sale. On unavailable rights or required fields return BLOCKED. Only reviewed synthetic/public claims may leave environment.
