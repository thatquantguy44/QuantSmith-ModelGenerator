# Workflow — Voluntary Tender Election Fulfillment on Open Loans
**QMG-20261218-05 | A — Securities finance | US/EU equity lending | draft design, not implemented**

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

Inputs: election,loan,owner authorization,option,cutoff,return ack,settlement; proration only when released; decisions before approved deadline. Comparator: first-come recall. Candidate: deadline min-cost flow. Evaluate weighted unmet, expense, deadlines; revoked election and revised cutoff. Gate: Reduce weighted unmet eligible elections 10%, zero unauthorized instructions.. Stress tender eligibility and acceptance distinct; no overrides. On unavailable rights or required fields return BLOCKED. Only reviewed synthetic/public claims may leave environment.
