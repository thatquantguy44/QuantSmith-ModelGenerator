# Roadmap — US Bank CRE Repricing versus Maturity Wall
**QMG-20261218-19 | B — Domestic/global quantitative research | US regional bank credit | draft design, not implemented**

Phase 0 (weeks 1–2): source and permission review for bank,quarter,release,CRE class,disclosed reset/maturity,delinquency,macro; accepted filing only; failed/merged banks retained; confirm whether public proxy supports target. Stop if baseline cannot be constructed.

Phase 1 (weeks 3–4): build synthetic negative fixtures and CRE/assets and historic delinquency. AC-001/002 gate.

Phase 2 (weeks 5–10): implement interval stress features + logistic panel; compare hierarchical competing-risk refinancing only if justified. Freeze evaluation. Improve four-quarter CRE delinquency Brier score 10% versus concentration/lagged delinquency. Treat this as a proposed threshold; preregister before looking at holdout. Reject if threshold fails or any mandatory constraint is violated; inconclusive if insufficient observations.

Phase 3 (through assumed month 7): test Brier, calibration, tail recall; missing maturities and failed banks, capacity and economics ($190m hypothetical bank exposure × 5bp assumed annual risk value); independent reviewer and shadow-mode approval. No committed schedule or owner; deployment separately approved.
