# WORKFLOW — Rule 201 Trigger and Stock-Loan Demand Elasticity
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
Domain inputs: security × timestamp: official restriction activation, quote/trade history, locates, security master incl delistings. Clock: At verified trigger timestamp or next open; never use final intraday low to decide earlier. Baseline: Return/volume Poisson count model; candidate: Threshold-local event panel with matching. Stress: Price crossing endogenous; repeated triggers, halts, exceptions and close-to-close misclassification.. Acceptance: Count deviance, fill noninferiority; ≥10% lower deviance, density/balance and placebo checks; otherwise predictive only.. On missing license or uncertain evidence block rather than fill with a proxy. Archive run manifest and claim ledger. No live execution.
