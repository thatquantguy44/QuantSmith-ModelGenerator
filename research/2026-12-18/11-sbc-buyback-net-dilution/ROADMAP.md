# Roadmap — Stock Compensation Net Dilution versus Buyback Offset
**QMG-20261218-11 | B — Domestic/global quantitative research | US equities | draft design, not implemented**

Phase 0 (weeks 1–2): source and permission review for issuer,accession,period,end shares,repurchased shares,award settlement,split factor; accepted filing before next-session decision, preserve restatements; confirm whether public proxy supports target. Stop if baseline cannot be constructed.

Phase 1 (weeks 3–4): build synthetic negative fixtures and buyback yield and lagged share growth. AC-001/002 gate.

Phase 2 (weeks 5–10): implement accession-aware share bridge + panel regression; compare interval issuance residual and delisted-issuer panel only if justified. Freeze evaluation. Improve next-year share growth MAE 10% over buyback yield and lagged growth. Treat this as a proposed threshold; preregister before looking at holdout. Reject if threshold fails or any mandatory constraint is violated; inconclusive if insufficient observations.

Phase 3 (through assumed month 4): test MAE, residual, evidence precision 98%; split and treasury retirement, capacity and economics ($250m monitored equity × 5bp assumed annual net decision value); independent reviewer and shadow-mode approval. No committed schedule or owner; deployment separately approved.
