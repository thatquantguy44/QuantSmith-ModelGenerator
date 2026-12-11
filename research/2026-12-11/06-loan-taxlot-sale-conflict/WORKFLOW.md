# WORKFLOW — Lendable Tax-Lot Sale Conflict Allocator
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
Domain inputs: account × lot × security: cost basis, holding period, on-loan quantity, availability, sale instruction, approved tax policy. Clock: At approved sale instruction; use only predecision lot and loan states; no future gains or final recall confirmation. Baseline: Highest eligible basis lot first; candidate: Mixed-integer cost-aware lot selector. Stress: Wash-sale interaction, unobserved other accounts, fungible securities versus bookkeeping lot assignment; no automatic tax certification.. Acceptance: Net modeled cost, settlement misses, tax-rule violations; ≥5% reduction and zero seeded eligibility breaches.. On missing license or uncertain evidence block rather than fill with a proxy. Archive run manifest and claim ledger. No live execution.
