# Roadmap — Municipal Tax-Equivalent Crossover Curve
**QMG-20261218-16 | B — Domestic/global quantitative research | US munis/Treasuries | draft design, not implemented**

Phase 0 (weeks 1–2): source and permission review for CUSIP,trade time,yield convention,call schedule,tax status,curve,bid/ask; known terms and quotes only; no future corrections; confirm whether public proxy supports target. Stop if baseline cannot be constructed.

Phase 1 (weeks 3–4): build synthetic negative fixtures and nominal muni/Treasury ratio. AC-001/002 gate.

Phase 2 (weeks 5–10): implement matched key-rate/call-adjusted curve; compare robust after-tax utility optimization only if justified. Freeze evaluation. Reduce cost-adjusted relative-value forecast error 10% vs nominal ratio. Treat this as a proposed threshold; preregister before looking at holdout. Reject if threshold fails or any mandatory constraint is violated; inconclusive if insufficient observations.

Phase 3 (through assumed month 6): test net yield error, tracking risk, turnover; AMT/taxable munis and call fixtures, capacity and economics ($170m eligible hypothetical exposure × 5bp annual net value); independent reviewer and shadow-mode approval. No committed schedule or owner; deployment separately approved.
