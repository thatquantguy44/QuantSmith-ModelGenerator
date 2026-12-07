# WORKFLOW — B20 — US Corporate Defined-Benefit Pension Discount-Rate Exposure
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
Domain inputs: as-filed pension note assets/liabilities, discount rate, sensitivities, planned contributions, asset mix, yield/returns; timestamp control: At filing accession; do not use later amended note; current yield scenario not realized future cash flow; holdout next annual contribution.. Hypothesis: Disclosure-derived liability duration and asset allocation improve next-year contribution-risk MAE by 10% over funded status alone.. Baseline Funded ratio and trailing contributions; candidate Disclosure-based duration/asset stress and panel forecast. Stress Discount-rate sensitivity disclosure incomplete; funding regulation and sponsor discretion confound.; fixture multiple plans, negative funded status, duration absent, non-US plan mix; metrics contribution MAE USD scaled by assets, stress ranking, extraction accuracy. Go only if ≥10% lower MAE and ≥98% verified numeric field precision; separate contributions from accounting expense. Retain failed runs. Human authorization is mandatory; no automatic downstream action.
