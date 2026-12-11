# PLAN — Rule 201 Trigger and Stock-Loan Demand Elasticity
Proposed for US listed equities. No implementation yet.
1. Adapter: security × timestamp: official restriction activation, quote/trade history, locates, security master incl delistings; preserve original records and create immutable availability timestamp. At verified trigger timestamp or next open; never use final intraday low to decide earlier.
2. Normalize identifiers, units and missing fields; reject clock or entitlement failures. Create synthetic fixture matching the stated grain.
3. Implement baseline Return/volume Poisson count model and candidate Threshold-local event panel with matching with identical feasible states and cost assumptions. Advanced alternative: Local randomization RD sensitivity, competing risk and heterogeneous demand; only proceed if ablation warrants complexity.
4. Replay/evaluate on rolling chronological holdouts; stress Price crossing endogenous; repeated triggers, halts, exceptions and close-to-close misclassification.
5. Decision review: Count deviance, fill noninferiority; ≥10% lower deviance, density/balance and placebo checks; otherwise predictive only.
Proposed functions load_asof(cutoff), normalize(rows), baseline(state), candidate(state), compare(results). Use statsmodels,linearmodels,scipy,polars. Map source/clock→REQ-001; comparator→REQ-002; model→REQ-003; metrics→REQ-004; immutable provenance→NFR-001. Inference stays read-only; reviewer approves any later shadow integration.
