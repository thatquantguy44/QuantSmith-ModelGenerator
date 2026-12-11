# WORKFLOW — US Earnings Guidance Interval Calibration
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
Domain inputs: issuer × metric × filing accession: guidance range, basis, fiscal period, release time, subsequent first reported outcome. Clock: After first verified public guidance; corrections become new events; outcome never input. Baseline: Unadjusted guidance endpoints with stated nominal calibration assumption; candidate: Hierarchical conformal calibration stratified by metric and horizon. Stress: Non-GAAP definition changes, selective guidance and withdrawn guidance, fiscal periods; include delistings.. Acceptance: Interval score, empirical coverage, extraction precision ≥98%; ≥10% score improvement at ≥70% eligible coverage.. On missing license or uncertain evidence block rather than fill with a proxy. Archive run manifest and claim ledger. No live execution.
