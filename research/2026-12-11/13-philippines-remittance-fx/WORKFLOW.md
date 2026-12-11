# WORKFLOW — Philippines Remittance Origin Mix and PHP Risk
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
Domain inputs: country/source × reference month: BSP USD remittances, published time, source exchange rates, local FX. Clock: At observed public monthly release, forecast following 30 days; not the reference month. Baseline: AR seasonal PHP volatility; candidate: Origin-weighted distributed lag. Stress: Reported sending countries may be intermediary banks; USD denomination need not equal source currency; apply zero/missing handling.. Acceptance: Volatility MAE, calibration and FX hedge RMSE; ≥10% error reduction and stable sign on held-out regimes.. On missing license or uncertain evidence block rather than fill with a proxy. Archive run manifest and claim ledger. No live execution.
