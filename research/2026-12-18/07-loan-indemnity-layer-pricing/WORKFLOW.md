# Workflow — Securities Loan Indemnity Deductible Attachment
**QMG-20261218-07 | A — Securities finance | US agency lending | draft design, not implemented**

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

Inputs: coverage ID, exclusions, limits, loss definition, collateral closeout; known approved scope before quote; realized loss labels later. Comparator: proportional notional cost. Candidate: payout waterfall Monte Carlo. Evaluate payout exactness, stress MAE; exclusions and exhausted aggregate limit. Gate: Improve stress-cost MAE 10% over proportional allocation and reproduce fixture payouts exactly.. Stress deductibles are hypothetical contract terms, not universal market features. On unavailable rights or required fields return BLOCKED. Only reviewed synthetic/public claims may leave environment.
