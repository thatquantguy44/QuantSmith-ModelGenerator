# Roadmap — Voluntary Tender Election Fulfillment on Open Loans
**QMG-20261218-05 | A — Securities finance | US/EU equity lending | draft design, not implemented**

Phase 0 (weeks 1–2): source and permission review for election,loan,owner authorization,option,cutoff,return ack,settlement; proration only when released; decisions before approved deadline; confirm whether public proxy supports target. Stop if baseline cannot be constructed.

Phase 1 (weeks 3–4): build synthetic negative fixtures and first-come recall. AC-001/002 gate.

Phase 2 (weeks 5–10): implement deadline min-cost flow; compare stochastic completion and tender proration only if justified. Freeze evaluation. Reduce weighted unmet eligible elections 10%, zero unauthorized instructions. Treat this as a proposed threshold; preregister before looking at holdout. Reject if threshold fails or any mandatory constraint is violated; inconclusive if insufficient observations.

Phase 3 (through assumed month 6): test weighted unmet, expense, deadlines; revoked election and revised cutoff, capacity and economics (500 elections × $200 net avoidable cost annually); independent reviewer and shadow-mode approval. No committed schedule or owner; deployment separately approved.
