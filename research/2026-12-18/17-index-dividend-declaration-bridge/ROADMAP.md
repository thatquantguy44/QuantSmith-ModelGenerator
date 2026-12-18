# Roadmap — Index Dividend Futures Declaration-to-Settlement Bridge
**QMG-20261218-17 | B — Domestic/global quantitative research | US index derivatives | draft design, not implemented**

Phase 0 (weeks 1–2): source and permission review for index members,divisor,declaration/ex-date,ordinary flag,contract calendar,quote; freeze announcement and membership as-of; confirm whether public proxy supports target. Stop if baseline cannot be constructed.

Phase 1 (weeks 3–4): build synthetic negative fixtures and trailing seasonal dividend growth. AC-001/002 gate.

Phase 2 (weeks 5–10): implement declared point bridge plus issuer hazard; compare hierarchical suspension and hedge optimization only if justified. Freeze evaluation. Reduce settlement forecast MAE 10% versus seasonal baseline, no increase in hedge ES. Treat this as a proposed threshold; preregister before looking at holdout. Reject if threshold fails or any mandatory constraint is violated; inconclusive if insufficient observations.

Phase 3 (through assumed month 7): test settlement MAE, hedge RMSE, ES; special dividend/rebalance, capacity and economics ($190m equivalent hypothetical exposure × 5bp net annual value, depth cap); independent reviewer and shadow-mode approval. No committed schedule or owner; deployment separately approved.
