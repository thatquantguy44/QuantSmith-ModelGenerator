# WORKFLOW — A10 — Counterparty Credit-Line Capacity Allocation under Loan Demand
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
Domain inputs: loan request, available inventory, fee, stressed marginal exposure coefficient, approved line and usage, response outcome; timestamp control: At request arrival only approved current limits and observed quote; include rejects, cancellations and future-demand uncertainty.. Hypothesis: A credit-line shadow-price allocation increases realized net fee contribution by 5% at fixed approved exposure limits.. Baseline Highest net fee per security then hard credit cap; candidate Constrained LP/MILP with dual credit shadow prices. Stress Marginal exposure not always additive; conservative approved approximation then exact check.; fixture line reduced before quote expiry, concurrent requests, no eligible capacity; metrics net contribution USD, credit usage, fill rate, opportunity regret. Go only if ≥5% higher cost-adjusted contribution with zero incremental limit breaches; noninferior fill rate. Retain failed runs. Human authorization is mandatory; no automatic downstream action.
