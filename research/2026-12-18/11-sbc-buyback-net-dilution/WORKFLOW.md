# Workflow — Stock Compensation Net Dilution versus Buyback Offset
**QMG-20261218-11 | B — Domestic/global quantitative research | US equities | draft design, not implemented**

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

Inputs: issuer,accession,period,end shares,repurchased shares,award settlement,split factor; accepted filing before next-session decision, preserve restatements. Comparator: buyback yield and lagged share growth. Candidate: accession-aware share bridge + panel regression. Evaluate MAE, residual, evidence precision 98%; split and treasury retirement. Gate: Improve next-year share growth MAE 10% over buyback yield and lagged growth.. Stress SBC expense not shares; weighted-average versus endpoint distinction. On unavailable rights or required fields return BLOCKED. Only reviewed synthetic/public claims may leave environment.
