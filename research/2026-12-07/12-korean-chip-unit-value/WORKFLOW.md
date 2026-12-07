# WORKFLOW — B12 — Korean Semiconductor Export Unit-Value versus Volume Cycle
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
Domain inputs: HS final code, value USD, quantity/unit, release revision, KRW, firm segment margins, historical mapping; timestamp control: First preliminary/revised release separately; HS mapping and segment weights fixed before period; no subsequent final data in early forecast.. Hypothesis: Fixed-mix quantity and unit-value innovations improve next-quarter semiconductor margin MAE by 10% vs aggregate export growth.. Baseline Lagged margins plus total semiconductor export growth; candidate Fixed-basket index decomposition and MIDAS panel. Stress Unit values are not transaction prices; quality changes and memory mix confound.; fixture HS recode or kg versus units; initial and final vintages differ; metrics margin MAE pp, direction accuracy, product coverage. Go only if ≥10% lower MAE and stable sign under unit/mix sensitivity; halt if quantity coverage insufficient. Retain failed runs. Human authorization is mandatory; no automatic downstream action.
