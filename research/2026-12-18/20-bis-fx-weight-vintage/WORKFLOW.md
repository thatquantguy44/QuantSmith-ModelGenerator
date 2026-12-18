# Workflow — BIS Effective FX Weight Vintage Import-Cost Exposure
**QMG-20261218-20 | B — Domestic/global quantitative research | Multi-country including EM | draft design, not implemented**

```mermaid
flowchart TD
 A[Authorized sources] --> B[As-of schema and fixtures]
 B --> C[Costed baseline]
 C --> D[Candidate and ablation]
 D --> E[Paired holdout]
 E --> F{Pass constraints and gate?}
 F -->|No| G[Negative or blocked result]
 F -->|Yes| H[Independent review and shadow]
```

Inputs: country,partner,weight vintage/release,FX,producer price release; prohibit weights based on future trade years; country holdout. Comparator: published NEER + AR. Candidate: frozen-weight panel distributed lag. Evaluate RMSE, sign stability, country holdout; future weight and inverted FX tests. Gate: Reduce six-month producer-price RMSE 10% versus broad NEER and lagged inflation.. Stress BIS weights reflect competition not importer-specific exposure; archived weights may be missing. On unavailable rights or required fields return BLOCKED. Only reviewed synthetic/public claims may leave environment.
