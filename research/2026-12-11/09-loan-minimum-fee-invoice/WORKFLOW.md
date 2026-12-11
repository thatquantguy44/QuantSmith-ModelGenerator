# WORKFLOW — Loan Minimum-Fee and Invoice Aggregation Assurance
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
Domain inputs: invoice group × contract × loan line: accruals, currency, group key, minimum fee, rounding convention, amendments. Clock: At invoice generation using effective approved schedule known by cutoff. Baseline: Round each line and sum; candidate: Decimal contractual grouping evaluator. Stress: Minimum may not apply to credits, netting or all counterparties; missing schedule means abstain.. Acceptance: Adjustment dollar MAE, exact cent matches; ≥20% fewer verified errors and all seeded boundary cases caught.. On missing license or uncertain evidence block rather than fill with a proxy. Archive run manifest and claim ledger. No live execution.
