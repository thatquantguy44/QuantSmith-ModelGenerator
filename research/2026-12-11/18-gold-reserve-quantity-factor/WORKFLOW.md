# WORKFLOW — Official Gold Reserve Quantity versus Valuation Factor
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
Domain inputs: country × reserve reporting period: gold quantity/value, publication date, gold spot, real rates, coverage. Clock: After each country's actual release; asynchronous countries not backfilled before publication. Baseline: Real yield and USD monthly regression; candidate: Quantity/valuation decomposition with lag-safe panel. Stress: Valuation methods differ, swaps and reclassification, missing official reporters; changes not necessarily market purchases.. Acceptance: Out-of-sample RMSE, calibration, net-cost simulation; ≥5% RMSE improvement; publication-delay placebo.. On missing license or uncertain evidence block rather than fill with a proxy. Archive run manifest and claim ledger. No live execution.
