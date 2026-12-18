# Roadmap — SOMA Small-Value Exercise Demand Decontamination
**QMG-20261218-04 | A — Securities finance | US Treasury lending | draft design, not implemented**

Phase 0 (weeks 1–2): source and permission review for operation_id,CUSIP,submission,acceptance,availability,type,announcement and result time; version amended dates; abstain on unknown type; confirm whether public proxy supports target. Stop if baseline cannot be constructed.

Phase 1 (weeks 3–4): build synthetic negative fixtures and pool operations by date. AC-001/002 gate.

Phase 2 (weeks 5–10): implement tagged quantile forecast; compare hierarchical censored-demand model only if justified. Freeze evaluation. Cut false scarcity alerts on exercises 20% and improve next-session pinball loss 5%. Treat this as a proposed threshold; preregister before looking at holdout. Reject if threshold fails or any mandatory constraint is violated; inconclusive if insufficient observations.

Phase 3 (through assumed month 4): test alert false-positive, pinball loss, tag precision 98%; same-day dual auctions and reschedule, capacity and economics (750 avoided alert reviews × $100 annually); independent reviewer and shadow-mode approval. No committed schedule or owner; deployment separately approved.
