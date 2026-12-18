# Workflow — Spin-Off Loan Multi-Asset Entitlement Ledger
**QMG-20261218-01 | A — Securities finance | US equities | draft design, not implemented**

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

Inputs: loan_id,event_id,asset,record date,ratio,settlement IDs; use accepted announcement versions known by decision, never final fractional price before release. Comparator: parent-only quantity reconciliation. Candidate: rational arithmetic multi-asset ledger. Evaluate unexplained quantity per asset and cost; revised ratio, fraction, duplicate settlement fixtures. Gate: Catch every seeded omission/duplicate and cut verified exception costs 20%.. Stress custodian distribution need not equal contractual borrower obligation. On unavailable rights or required fields return BLOCKED. Only reviewed synthetic/public claims may leave environment.
