# WORKFLOW — A02 — Treasury Futures Margin Shock to Repo Demand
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
Domain inputs: contract, signed category position, futures settlement price, multiplier, rate/volume vintage, issuance controls; timestamp control: Weekly COT after actual Friday publication; settlement and OFR releases after their published timestamps; forecast next five sessions.. Hypothesis: Lag-safe futures-margin proxies improve five-day funding-volume tail forecasts by 10% over repo-only history.. Baseline Historical repo volume and rate lags; candidate Quantile regression using signed margin shock proxies. Stress COT categories do not identify basis trades; reverse causality and double counting.; fixture Tuesday position observed only Friday; futures roll must not create cash loss; metrics pinball loss, exceedance calibration, alert precision. Go only if ≥10% lower holdout 90th-percentile pinball loss at comparable coverage; robust excluding 2020. Retain failed runs. Human authorization is mandatory; no automatic downstream action.
