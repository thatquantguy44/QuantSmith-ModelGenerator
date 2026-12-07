# WORKFLOW — B16 — India Small-Cap Mutual Fund Flow Pressure and Exit Costs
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
Domain inputs: AMFI release category flows, fund-level flows/AUM, lagged disclosed holdings, ADV, quotes, fees; timestamp control: Only published monthly reports and previously available holdings; fund-level missingness not imputed from aggregate as fact.. Hypothesis: Flow-to-lagged-holdings pressure improves next-month liquidity-tail pinball loss by 10% vs ADV and volatility.. Baseline ADV/volatility-only liquidity risk; candidate Flow-weighted pressure quantile panel. Stress Flows react to returns; public aggregate insufficient for stock attribution.; fixture flow release after month end; dissolved fund; stale holdings; metrics pinball loss, tail alert recall, realized slippage. Go only if ≥10% lower pinball loss with matched alert rate; stable across excluded fund families. Retain failed runs. Human authorization is mandatory; no automatic downstream action.
