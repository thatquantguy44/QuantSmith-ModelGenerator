# WORKFLOW — SOFR Volume-Median Influence and Clearing-Mix Sensitivity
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
Domain inputs: business day × rate percentile: published SOFR quantiles/volume; optional eligible transaction rates/weights. Clock: After actual benchmark release; freeze vintage and model next release; no intraday assumption. Baseline: Persistence and trailing median move; candidate: Partial-identification bounds using published quantiles. Stress: Quantile interpolation not identified; compositional filtering, unknown G, benchmark revisions; compare wide honest bounds.. Acceptance: Interval coverage at least 90% for nominal 90% bands and ≥10% lower interval score vs baseline; no claim of exact influence with aggregates.. On missing license or uncertain evidence block rather than fill with a proxy. Archive run manifest and claim ledger. No live execution.
