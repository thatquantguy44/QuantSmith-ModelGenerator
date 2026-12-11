# WORKFLOW — Primary-Dealer Receive/Deliver Fail Imbalance Monitor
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
Domain inputs: week × asset category: cumulative receive/deliver fails, financing volume, release date and revisions. Clock: First public release after reporting week; forecast next not-yet-published week. Baseline: Trailing gross fails quantile; candidate: Quantile regression with lagged normalized imbalance. Stress: Fails include outright trades; no inferred dealer identity or causal direction; test category breaks and zero totals.. Acceptance: Pinball loss, alert precision; ≥10% improvement at same false alert rate.. On missing license or uncertain evidence block rather than fill with a proxy. Archive run manifest and claim ledger. No live execution.
