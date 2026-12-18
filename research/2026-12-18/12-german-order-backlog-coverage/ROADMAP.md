# Roadmap — German Unfilled Order Coverage and Industrial Revenue
**QMG-20261218-12 | B — Domestic/global quantitative research | Germany/EU industrial equities | draft design, not implemented**

Phase 0 (weeks 1–2): source and permission review for sector,month,release,backlog,turnover,orders,price adjustment,vintage; join release time to next session; prior issuer exposures; confirm whether public proxy supports target. Stop if baseline cannot be constructed.

Phase 1 (weeks 3–4): build synthetic negative fixtures and lagged orders and production. AC-001/002 gate.

Phase 2 (weeks 5–10): implement mixed-frequency distributed lag; compare state-space latent conversion residual only if justified. Freeze evaluation. Improve next-quarter revenue-growth MAE 10% beyond new orders and production. Treat this as a proposed threshold; preregister before looking at holdout. Reject if threshold fails or any mandatory constraint is violated; inconclusive if insufficient observations.

Phase 3 (through assumed month 5): test MAE, sector holdout; incompatible units and future revisions, capacity and economics ($200m monitored exposure × 5bp assumed annual decision value); independent reviewer and shadow-mode approval. No committed schedule or owner; deployment separately approved.
