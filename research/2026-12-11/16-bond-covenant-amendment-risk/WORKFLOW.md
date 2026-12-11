# WORKFLOW — US Corporate Bond Covenant Amendment Risk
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
Domain inputs: issuer × issue × indenture version: executed/amended documents, filing timestamps, approved clause taxonomy, credit events. Clock: At filed amendment timestamp and independently approved mapping; future agreement or outcome excluded. Baseline: Rating/leverage logistic; candidate: Clause-difference extraction + hierarchical hazard. Stress: Amendments endogenous to distress; missing exhibits and applicability, legal uncertainty; avoid causal claim.. Acceptance: Brier, calibration, ≥98% clause evidence precision; ≥10% Brier gain and no unsupported clause classification.. On missing license or uncertain evidence block rather than fill with a proxy. Archive run manifest and claim ledger. No live execution.
