# WORKFLOW — A04 — Cash Equity versus Total-Return Swap Financing Frontier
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
Domain inputs: spot quotes, swap financing spread, dividend terms, reset dates, initial/variation margin, legal/tax treatment; timestamp control: Use executable quotes before decision; terms effective and received at t; never use realized dividends as expectations.. Hypothesis: A matched cash/TRS cost frontier reduces realized all-in holding cost by 5% for legally comparable exposures.. Baseline Physical cash financing benchmark under same exposure; candidate Constrained scenario cost frontier. Stress Public swap prints omit negotiated economics; tax/legal equivalence not assumed.; fixture swap quote indicative only; dividend adjustment differs; fail closed; metrics net annualized cost bps, hedge error, margin ES, feasible capacity. Go only if ≥5% cost reduction at matched exposure; no worse stress ES or eligibility breaches. Retain failed runs. Human authorization is mandatory; no automatic downstream action.
