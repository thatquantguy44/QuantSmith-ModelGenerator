# WORKFLOW — Settlement-Aware SFT Principal Accrual Reconstruction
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
Domain inputs: trade ID × settlement leg × day: signed cash, quantities, contractual accrual start/end basis, correction versions, rate and invoice. Clock: At daily close use confirmed events and approved terms recorded before close; later correction produces a new version. Baseline: Booked notional times daily rate; candidate: Event-sourced decimal accrual ledger. Stress: Partial start, reversed payment, failed end leg, contractual trade-date exception; do not assume settled basis always applies.. Acceptance: Dollar MAE and exception precision; ≥25% lower adjudicated absolute error and 100% seeded principal errors detected.. On missing license or uncertain evidence block rather than fill with a proxy. Archive run manifest and claim ledger. No live execution.
