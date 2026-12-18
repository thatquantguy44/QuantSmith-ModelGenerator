# Roadmap — US Continuing-Lease Shelter Inflation Cohort Filter
**QMG-20261218-18 | B — Domestic/global quantitative research | US inflation and rates | draft design, not implemented**

Phase 0 (weeks 1–2): source and permission review for reference month,first release,CPI rent/OER,proxy vintage; monthly decisions after release; freeze lag weights before holdout; confirm whether public proxy supports target. Stop if baseline cannot be constructed.

Phase 1 (weeks 3–4): build synthetic negative fixtures and AR(3) and raw new-rent proxy. AC-001/002 gate.

Phase 2 (weeks 5–10): implement nonnegative distributed lag; compare latent lease-reset state-space model only if justified. Freeze evaluation. Reduce six-month shelter forecast RMSE 10% versus AR and raw new-rent proxy. Treat this as a proposed threshold; preregister before looking at holdout. Reject if threshold fails or any mandatory constraint is violated; inconclusive if insufficient observations.

Phase 3 (through assumed month 5): test six-month RMSE, coverage; release delay and regime breaks, capacity and economics ($160m duration-sensitive hypothetical assets × 5bp annual decision value); independent reviewer and shadow-mode approval. No committed schedule or owner; deployment separately approved.
