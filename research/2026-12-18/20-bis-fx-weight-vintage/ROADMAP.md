# Roadmap — BIS Effective FX Weight Vintage Import-Cost Exposure
**QMG-20261218-20 | B — Domestic/global quantitative research | Multi-country including EM | draft design, not implemented**

Phase 0 (weeks 1–2): source and permission review for country,partner,weight vintage/release,FX,producer price release; prohibit weights based on future trade years; country holdout; confirm whether public proxy supports target. Stop if baseline cannot be constructed.

Phase 1 (weeks 3–4): build synthetic negative fixtures and published NEER + AR. AC-001/002 gate.

Phase 2 (weeks 5–10): implement frozen-weight panel distributed lag; compare hierarchical time-varying pass-through with weight uncertainty only if justified. Freeze evaluation. Reduce six-month producer-price RMSE 10% versus broad NEER and lagged inflation. Treat this as a proposed threshold; preregister before looking at holdout. Reject if threshold fails or any mandatory constraint is violated; inconclusive if insufficient observations.

Phase 3 (through assumed month 5): test RMSE, sign stability, country holdout; future weight and inverted FX tests, capacity and economics ($150m hypothetical monitoring exposure × 5bp annual net value); independent reviewer and shadow-mode approval. No committed schedule or owner; deployment separately approved.
