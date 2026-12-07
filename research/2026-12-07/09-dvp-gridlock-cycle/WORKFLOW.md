# WORKFLOW — A09 — DvP Settlement Gridlock Cycle Feasibility
```mermaid
flowchart LR
 A[Rights and source] --> B[As-of validation]
 B --> C[Domain fixture]
 C --> D[Matched baseline]
 D --> E[Candidate]
 E --> F[Holdout and costs]
 F --> G{Gate met?}
 G -->|No| H[Negative or blocked]
 G -->|Yes| I[Human shadow review]
```
Domain inputs: obligation edge, cash USD, security ID, shares, deadlines, balances, platform capability, legal netting permission; timestamp control: At settlement decision use confirmed balances and currently accepted instructions; atomic cycles only when platform explicitly supports them.. Hypothesis: A permitted atomic-cycle scheduler lowers peak prefunded cash by 10% versus FIFO without increasing late obligations.. Baseline FIFO with cash prefunding; candidate MILP cycle selection with cash and security conservation. Stress Payment-system research cannot establish legal DvP batch support; no unilateral netting.; fixture three-node cash cycle but one leg lacks securities; reject non-atomic platform; metrics peak prefund, weighted lateness, throughput, invariant violations. Go only if ≥10% lower peak cash with zero additional missed deadlines or conservation violations. Retain failed runs. Human authorization is mandatory; no automatic downstream action.
