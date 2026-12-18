# Roadmap — Margin Minimum Transfer Amount Residual Risk
**QMG-20261218-06 | A — Securities finance | US/EU bilateral SFT | draft design, not implemented**

Phase 0 (weeks 1–2): source and permission review for agreement,threshold,MTA,rounding,marks,call and settlement timestamps; approved version only, pending call not settled; confirm whether public proxy supports target. Stop if baseline cannot be constructed.

Phase 1 (weeks 3–4): build synthetic negative fixtures and call whenever eligible threshold reached. AC-001/002 gate.

Phase 2 (weeks 5–10): implement discrete-event residual ledger; compare constrained MDP with settlement lag only if justified. Freeze evaluation. Reduce margin processing expense 10% without increased tail uncovered exposure. Treat this as a proposed threshold; preregister before looking at holdout. Reject if threshold fails or any mandatory constraint is violated; inconclusive if insufficient observations.

Phase 3 (through assumed month 5): test cost, uncovered ES, reconciliation; threshold equality, negative return, rounding to zero, capacity and economics (950 net avoided discretionary manual actions × $100 annually); independent reviewer and shadow-mode approval. No committed schedule or owner; deployment separately approved.
