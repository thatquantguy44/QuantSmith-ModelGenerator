# Workflow — Repo Ex-Coupon Collateral Coverage Discontinuity
**QMG-20261218-02 | A — Securities finance | US/UK bonds | draft design, not implemented**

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

Inputs: bond, coupon schedule, price convention, ex-date, receivable status, haircut; as-of approved terms and marks before margin run. Comparator: clean price or stale dirty mark. Candidate: coupon-state coverage ledger. Evaluate false alerts, missed deficits and cent reconciliation; negative AI where allowed and double count fixtures. Gate: Reduce false margin alerts 25% with zero seeded missed coverage deficits.. Stress coupon receipt/ownership and ex-date conventions differ. On unavailable rights or required fields return BLOCKED. Only reviewed synthetic/public claims may leave environment.
