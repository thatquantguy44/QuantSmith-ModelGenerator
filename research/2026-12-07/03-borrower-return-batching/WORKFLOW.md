# WORKFLOW — A03 — Borrower-Initiated Return Batch Timing and Relending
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
Domain inputs: loan_id, return_notice_time, actual_settlement_time, security, shares, relending demand, cutoffs; timestamp control: Predict on received return notice; only settlement confirmation permits new delivery; retain censored outstanding loans.. Hypothesis: Return-event hazard with cutoff-aware relending lowers realized inventory idle hours by 10% without treating unsettled returns as free stock.. Baseline Fixed expected return lag plus settled-only FIFO; candidate Competing-risk return completion survival and time-window assignment. Stress Borrower return notices not guaranteed; competing recalls and endogenous demand.; fixture late partial return and cancellation after notice; censored loan still open; metrics idle-share-hours, settlement SLA, net fee, failed deliveries. Go only if ≥10% fewer idle-share-hours and no incremental failed delivery on matched replay. Retain failed runs. Human authorization is mandatory; no automatic downstream action.
