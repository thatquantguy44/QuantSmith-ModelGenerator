# Roadmap — Chile UF Mortgage Indexation Asset-Liability Gap
**QMG-20261218-14 | B — Domestic/global quantitative research | Chile bank credit and CLP rates | draft design, not implemented**

Phase 0 (weeks 1–2): source and permission review for bank,quarter,UF asset/liability,announced daily path,NII,curve; use monthly schedule only after publication and filing as-of; confirm whether public proxy supports target. Stop if baseline cannot be constructed.

Phase 1 (weeks 3–4): build synthetic negative fixtures and nominal rates and loan growth. AC-001/002 gate.

Phase 2 (weeks 5–10): implement indexation-aware distributed lag; compare partial identification with derivatives bounds only if justified. Freeze evaluation. Improve next-quarter bank NII MAE 10% over nominal-rate model. Treat this as a proposed threshold; preregister before looking at holdout. Reject if threshold fails or any mandatory constraint is violated; inconclusive if insufficient observations.

Phase 3 (through assumed month 6): test NII MAE and stress calibration; unpublished UF schedule test, capacity and economics ($180m monitoring exposure × 5bp assumed annual risk value); independent reviewer and shadow-mode approval. No committed schedule or owner; deployment separately approved.
