# Roadmap — Securities Loan Indemnity Deductible Attachment
**QMG-20261218-07 | A — Securities finance | US agency lending | draft design, not implemented**

Phase 0 (weeks 1–2): source and permission review for coverage ID, exclusions, limits, loss definition, collateral closeout; known approved scope before quote; realized loss labels later; confirm whether public proxy supports target. Stop if baseline cannot be constructed.

Phase 1 (weeks 3–4): build synthetic negative fixtures and proportional notional cost. AC-001/002 gate.

Phase 2 (weeks 5–10): implement payout waterfall Monte Carlo; compare robust tail allocation with sparse-loss bounds only if justified. Freeze evaluation. Improve stress-cost MAE 10% over proportional allocation and reproduce fixture payouts exactly. Treat this as a proposed threshold; preregister before looking at holdout. Reject if threshold fails or any mandatory constraint is violated; inconclusive if insufficient observations.

Phase 3 (through assumed month 7): test payout exactness, stress MAE; exclusions and exhausted aggregate limit, capacity and economics ($300m hypothetical covered balance × 3bp avoided annual underpricing); independent reviewer and shadow-mode approval. No committed schedule or owner; deployment separately approved.
