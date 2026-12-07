# WORKFLOW — A05 — Beneficial-Owner Lending Mandate Effective-Date Drift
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
Domain inputs: mandate version, signed/received/effective timestamps, rule scope, grandfather flag, loan origination and status; timestamp control: Evaluate at origination and every effective rule transition using only received signed versions; future effective amendments are not retroactive.. Hypothesis: Event-sourced authorization replay catches all seeded grandfathering/expiry violations and reduces manual false flags by 25%.. Baseline Latest mandate snapshot applied to all loans; candidate Bitemporal rules and transition replay. Stress Text is not legal approval; missing grandfather clause means escalation.; fixture future-dated restriction with grandfathered legacy loan; ambiguous exception; metrics seeded violation recall, false flags, rule provenance completeness. Go only if 100% seeded unauthorized cases detected; ≥25% fewer false flags; every decision cites rule version. Retain failed runs. Human authorization is mandatory; no automatic downstream action.
