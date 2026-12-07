# WORKFLOW — B13 — US Intangible Capital Depreciation Identification Bounds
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
Domain inputs: as-filed R&D, capitalized software/intangibles, book equity, industry, delistings, return/ROIC outcomes; timestamp control: At EDGAR accession availability; annual/quarterly units align; estimates trained only past data; preserve missing R&D as missing.. Hypothesis: A range of plausible industry-specific depreciation rates yields more stable net-of-cost value rankings and improves holdout ROIC forecast MAE by 5% versus fixed depreciation.. Baseline Standard book-to-market and fixed-depreciation intangible factor; candidate Partial-identification rank intervals and abstention. Stress Existing intangible factors are established; proposed novelty is uncertainty bounds, not capitalization itself.; fixture R&D omitted versus zero; acquired intangible double count; delisted company; metrics ROIC MAE, rank stability, coverage, net turnover-adjusted return. Go only if ≥5% ROIC MAE improvement vs fixed model, rank coverage ≥60%; net return reported not assumed. Retain failed runs. Human authorization is mandatory; no automatic downstream action.
