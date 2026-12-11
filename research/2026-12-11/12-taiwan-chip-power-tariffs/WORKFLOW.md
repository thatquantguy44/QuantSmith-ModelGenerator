# WORKFLOW — Taiwan Semiconductor Electricity Tariff Pass-Through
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
Domain inputs: issuer × quarter × tariff class: public tariff notices, power consumption/disclosures, revenue, capacity utilization, FX. Clock: After verified tariff announcement and relevant filing publication; treatment dates separate from implementation. Baseline: Lagged margin + utilization + FX panel; candidate: Exposure-weighted panel with tariff effective-date events. Stress: Tariff exposure and electricity intensity often undisclosed, contracts and energy hedges differ, customer price resets.. Acceptance: Margin MAE, out-of-issuer error; ≥10% improvement and sign stability; no causal claim absent parallel trends.. On missing license or uncertain evidence block rather than fill with a proxy. Archive run manifest and claim ledger. No live execution.
