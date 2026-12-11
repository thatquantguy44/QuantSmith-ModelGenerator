# WORKFLOW — New Zealand Dairy Auction Product-Mix and NZD Risk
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
Domain inputs: auction event × product × delivery period: product price, supply/volume, timestamp, historical basket, FX. Clock: At published event results, next executable market session; weights pre-event and never contemporaneous sold mix. Baseline: Headline GDT index change + FX persistence; candidate: Fixed-basket distributed lag. Stress: Selection of traded products, contract month changes, FX reaction before result access; no fill claim.. Acceptance: NZD volatility/revenue forecast MAE, net hedge cost; ≥10% improvement across held-out events.. On missing license or uncertain evidence block rather than fill with a proxy. Archive run manifest and claim ledger. No live execution.
