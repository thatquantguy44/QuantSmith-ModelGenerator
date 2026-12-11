# WORKFLOW — Securities-Lending Fee Currency Translation Attribution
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
Domain inputs: loan × currency × day: local accrual, reporting FX source, conversion policy, booking and corrections. Clock: At daily reporting cut use only rates actually published/approved; later FX fixes create new snapshots. Baseline: Compare USD revenue day-over-day; candidate: Decimal exact decomposition with separately reported interaction. Stress: Inverse currency quote, mismatched timezone, rounded values, holiday carry; ECB reference is not a fill.. Acceptance: Residual dollars and exception precision; ≥90% residual reduction, exact synthetic identity to cent.. On missing license or uncertain evidence block rather than fill with a proxy. Archive run manifest and claim ledger. No live execution.
