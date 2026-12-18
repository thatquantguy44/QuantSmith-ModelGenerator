# Workflow — Margin Minimum Transfer Amount Residual Risk
**QMG-20261218-06 | A — Securities finance | US/EU bilateral SFT | draft design, not implemented**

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

Inputs: agreement,threshold,MTA,rounding,marks,call and settlement timestamps; approved version only, pending call not settled. Comparator: call whenever eligible threshold reached. Candidate: discrete-event residual ledger. Evaluate cost, uncovered ES, reconciliation; threshold equality, negative return, rounding to zero. Gate: Reduce margin processing expense 10% without increased tail uncovered exposure.. Stress contract rules differ; no discretionary delay of required calls. On unavailable rights or required fields return BLOCKED. Only reviewed synthetic/public claims may leave environment.
