# WORKFLOW — Poland EU Recovery Disbursement to Construction Backlog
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
Domain inputs: project/milestone × dated decision × issuer: payment request, authorization, actual disbursement, award, backlog, EUR/PLN. Clock: At publication of official decision; do not treat approval as cash receipt. Baseline: Announced national program total plus lagged backlog; candidate: Multi-state milestone ledger and distributed lag panel. Stress: No reliable allocation to specific company; avoid double counting amendments; staggered macro confounding.. Acceptance: Backlog MAE, evidence-state precision ≥98%; ≥10% MAE improvement across issuer holdouts.. On missing license or uncertain evidence block rather than fill with a proxy. Archive run manifest and claim ledger. No live execution.
