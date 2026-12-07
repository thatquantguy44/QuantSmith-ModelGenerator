# WORKFLOW — B19 — International ETF Holiday Fair-Value Hedge Error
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
Domain inputs: ETF quotes, public holdings snapshots, official NAV methodology, local calendars/closes, FX and proxy futures; timestamp control: Freeze as-of holdings and local market close; only proxy moves observed before decision; next open is outcome, not feature.. Hypothesis: Market-clock-adjusted proxy fair value reduces next-open basket hedge error by 10% versus unadjusted local-close NAV and simple regional beta.. Baseline Local-close NAV and simple regional beta; candidate Market-clock conditional fair-value interval. Stress ETF portfolio may change and fair valuation vendor methodology is unknown.; fixture US holiday/local market open, daylight saving, already fair-valued official NAV; metrics next-open hedge RMSE, interval coverage, net spread cost. Go only if ≥10% lower RMSE vs both baselines; report official fair-valued NAV separately; no arbitrage claim. Retain failed runs. Human authorization is mandatory; no automatic downstream action.
