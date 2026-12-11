# WORKFLOW — Stock Split Loan Entitlement Quantity Reconciliation
```mermaid
flowchart LR
 A[Approved sources] --> B[Availability gate]
 B --> C[Baseline]
 C --> D[Candidate]
 D --> E[Matched holdout]
 E --> F{Acceptance gate}
 F -->|Pass| G[Human shadow review]
 F -->|Fail| H[Negative result]
```
Domain inputs: loan × event × allocation: official ratio numerator/denominator, effective date, receipt, entitlement, fractional disposition, corrections. Clock: At event notice for provisional check; final reconciliation only when confirmed allocation available. Baseline: Rounded post-split quantity check; candidate: Rational-number entitlement ledger. Stress: Reverse split, fractional rules differ, late correction, special distributions; do not assume universal rounding.. Acceptance: 100% seeded mismatches, ≥25% fewer false escalations, zero duplicate claims.. On missing license or uncertain evidence block rather than fill with a proxy. Archive run manifest and claim ledger. No live execution.
