# WORKFLOW — CCP Cash-Margin Remuneration Opportunity Cost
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
Domain inputs: member × margin account × day: balances, credited rates, value dates, eligible securities, haircuts, treasury rates. Clock: Before authorized daily collateral decision; only published terms and available balances; reconcile realized credits later. Baseline: Fixed cash fraction; candidate: Linear collateral carry optimization. Stress: Interest treatment varies by account/CCP; do not assume SOFR remuneration or access to all collateral.. Acceptance: Net carry, credit residual and coverage; ≥5% lower cost, zero coverage breaches.. On missing license or uncertain evidence block rather than fill with a proxy. Archive run manifest and claim ledger. No live execution.
