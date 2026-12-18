# Roadmap — Spin-Off Loan Multi-Asset Entitlement Ledger
**QMG-20261218-01 | A — Securities finance | US equities | draft design, not implemented**

Phase 0 (weeks 1–2): source and permission review for loan_id,event_id,asset,record date,ratio,settlement IDs; use accepted announcement versions known by decision, never final fractional price before release; confirm whether public proxy supports target. Stop if baseline cannot be constructed.

Phase 1 (weeks 3–4): build synthetic negative fixtures and parent-only quantity reconciliation. AC-001/002 gate.

Phase 2 (weeks 5–10): implement rational arithmetic multi-asset ledger; compare SMT-verified obligation DAG only if justified. Freeze evaluation. Catch every seeded omission/duplicate and cut verified exception costs 20%. Treat this as a proposed threshold; preregister before looking at holdout. Reject if threshold fails or any mandatory constraint is violated; inconclusive if insufficient observations.

Phase 3 (through assumed month 4): test unexplained quantity per asset and cost; revised ratio, fraction, duplicate settlement fixtures, capacity and economics (1,000 avoided exceptions × $125 net annually); independent reviewer and shadow-mode approval. No committed schedule or owner; deployment separately approved.
