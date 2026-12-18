# Workflow — SOMA Small-Value Exercise Demand Decontamination
**QMG-20261218-04 | A — Securities finance | US Treasury lending | draft design, not implemented**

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

Inputs: operation_id,CUSIP,submission,acceptance,availability,type,announcement and result time; version amended dates; abstain on unknown type. Comparator: pool operations by date. Candidate: tagged quantile forecast. Evaluate alert false-positive, pinball loss, tag precision 98%; same-day dual auctions and reschedule. Gate: Cut false scarcity alerts on exercises 20% and improve next-session pinball loss 5%.. Stress voluntary participants not whole market; public availability may be incomplete. On unavailable rights or required fields return BLOCKED. Only reviewed synthetic/public claims may leave environment.
