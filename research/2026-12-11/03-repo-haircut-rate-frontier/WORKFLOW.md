# WORKFLOW — Repo Haircut–Rate Joint Quote Frontier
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
Domain inputs: RFQ × simultaneous quote pair: cash, collateral value, haircut convention, executable rate, term, fees, risk terms. Clock: Before quote expiry; only alternatives executable at identical decision time. Baseline: Lowest eligible rate; candidate: Cost-normalized Pareto frontier. Stress: Negative haircut or alternative convention, expired quote, package/netting confounding; reject invalid conversion.. Acceptance: Net cost per cash dollar, quote coverage; ≥5% improvement, no higher approved risk or legal violations.. On missing license or uncertain evidence block rather than fill with a proxy. Archive run manifest and claim ledger. No live execution.
