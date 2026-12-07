# WORKFLOW — A08 — Prospective Loan Transparency and Fee Dispersion Study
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
Domain inputs: rule scope, actual dissemination timestamp, fee observations, term, security, volume and eligible participants; timestamp control: Freeze eligibility and outcome definition before actual event; public dissemination deferred beyond 24-month horizon under verified order; no pre-event results claimed.. Hypothesis: After verified dissemination, matched-security fee dispersion falls at least 10% relative to unaffected controls without lower eligible participation.. Baseline Matched pre-event fee-dispersion panel; candidate Prospective difference-in-differences with event-time effects. Stress Policy timing may change; spillovers and vendor coverage changes invalidate controls.; fixture placebo date, rule scope revision, no public feed, delayed publication; metrics dispersion ratio, pre-trend test, coverage, participation. Go only if BLOCKED empirical until actual release and ≥6 months comparable pre/post history; then ≥10% decline and noninferior participation. Retain failed runs. Human authorization is mandatory; no automatic downstream action.
