# Roadmap — Tiered Securities-Loan Fee Schedule Marginal Economics
**QMG-20261218-10 | A — Securities finance | US/EU lending | draft design, not implemented**

Phase 0 (weeks 1–2): source and permission review for schedule,scope,volume units,tiers,rule type,effective version,balances; freeze before allocation; final realized volumes only outcome; confirm whether public proxy supports target. Stop if baseline cannot be constructed.

Phase 1 (weeks 3–4): build synthetic negative fixtures and flat mean fee. AC-001/002 gate.

Phase 2 (weeks 5–10): implement piecewise fee ledger and allocation; compare stochastic-demand MILP with tier cliffs only if justified. Freeze evaluation. Improve modeled net contribution 5%, detect all seeded boundary errors. Treat this as a proposed threshold; preregister before looking at holdout. Reject if threshold fails or any mandatory constraint is violated; inconclusive if insufficient observations.

Phase 3 (through assumed month 4): test marginal contribution and exact reconciliation; boundary, all-volume drop, overlap, capacity and economics ($425m eligible balances × 2bp assumed annual contribution); independent reviewer and shadow-mode approval. No committed schedule or owner; deployment separately approved.
