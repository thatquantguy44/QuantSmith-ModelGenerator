# Roadmap — Repo Ex-Coupon Collateral Coverage Discontinuity
**QMG-20261218-02 | A — Securities finance | US/UK bonds | draft design, not implemented**

Phase 0 (weeks 1–2): source and permission review for bond, coupon schedule, price convention, ex-date, receivable status, haircut; as-of approved terms and marks before margin run; confirm whether public proxy supports target. Stop if baseline cannot be constructed.

Phase 1 (weeks 3–4): build synthetic negative fixtures and clean price or stale dirty mark. AC-001/002 gate.

Phase 2 (weeks 5–10): implement coupon-state coverage ledger; compare scenario bounds for delayed coupon receipts only if justified. Freeze evaluation. Reduce false margin alerts 25% with zero seeded missed coverage deficits. Treat this as a proposed threshold; preregister before looking at holdout. Reject if threshold fails or any mandatory constraint is violated; inconclusive if insufficient observations.

Phase 3 (through assumed month 5): test false alerts, missed deficits and cent reconciliation; negative AI where allowed and double count fixtures, capacity and economics (1,100 investigations × $100 net annually); independent reviewer and shadow-mode approval. No committed schedule or owner; deployment separately approved.
