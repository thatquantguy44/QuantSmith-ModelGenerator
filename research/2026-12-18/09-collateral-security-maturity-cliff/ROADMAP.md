# Roadmap — Collateral Security Maturity Coverage Cliff
**QMG-20261218-09 | A — Securities finance | US Treasury collateral | draft design, not implemented**

Phase 0 (weeks 1–2): source and permission review for CUSIP,maturity,coupon,lot,pledge,coverage,lead time; issue terms known before planning; no unsettled proceeds counted; confirm whether public proxy supports target. Stop if baseline cannot be constructed.

Phase 1 (weeks 3–4): build synthetic negative fixtures and replace on maturity day. AC-001/002 gate.

Phase 2 (weeks 5–10): implement time-expanded LP ladder; compare robust settlement lag and redemption cash scenarios only if justified. Freeze evaluation. Reduce peak coverage-shortfall ES 10% without larger carrying budget. Treat this as a proposed threshold; preregister before looking at holdout. Reject if threshold fails or any mandatory constraint is violated; inconclusive if insufficient observations.

Phase 3 (through assumed month 6): test shortfall ES, cost; holiday maturity and pending proceeds, capacity and economics ($500m collateral × 2bp assumed net annual transfer/buffer cost reduction); independent reviewer and shadow-mode approval. No committed schedule or owner; deployment separately approved.
