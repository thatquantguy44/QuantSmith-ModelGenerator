# WORKFLOW — Turkey IAS 29 Monetary Gain/Loss Comparability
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
Domain inputs: issuer × fiscal period × filing version: inflation indices, restated line items, monetary result, cash flow, functional currency. Clock: After official filing and index release; prior vintages remain unchanged. Baseline: Reported nominal/raw margin ranking; candidate: Accounting normalization with reconciliation and abstention. Stress: Applying restatement twice, functional currency mismatch, IFRS changes; missing disclosed index or policy means block.. Acceptance: Reconciliation residual and cash-flow MAE; ≥98% extraction precision, ≥10% MAE improvement at ≥60% coverage.. On missing license or uncertain evidence block rather than fill with a proxy. Archive run manifest and claim ledger. No live execution.
