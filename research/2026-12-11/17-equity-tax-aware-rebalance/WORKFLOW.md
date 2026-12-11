# WORKFLOW — Tax-Aware Multi-Account Equity Rebalancing Under Wash-Sale Constraints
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
Domain inputs: account × lot × daily trade: basis, holdings, purchases within review window, exposure mapping, tax assumptions. Clock: Before proposed rebalance using approved current and prior trades; future purchases controlled by explicit policy, not known future prices. Baseline: Periodic rebalance + separate loss harvesting; candidate: Mixed-integer multi-account optimizer. Stress: Substantially identical classification legally uncertain; household/account scope incomplete; deferred tax not permanent alpha.. Acceptance: After-tax terminal liquidation value, tracking error, violations; ≥10% cost improvement and zero seeded prohibited cases.. On missing license or uncertain evidence block rather than fill with a proxy. Archive run manifest and claim ledger. No live execution.
