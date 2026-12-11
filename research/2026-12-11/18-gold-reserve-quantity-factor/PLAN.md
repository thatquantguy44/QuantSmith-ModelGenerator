# PLAN — Official Gold Reserve Quantity versus Valuation Factor
Proposed for Global gold, real rates and reserve holders. No implementation yet.
1. Adapter: country × reserve reporting period: gold quantity/value, publication date, gold spot, real rates, coverage; preserve original records and create immutable availability timestamp. After each country's actual release; asynchronous countries not backfilled before publication.
2. Normalize identifiers, units and missing fields; reject clock or entitlement failures. Create synthetic fixture matching the stated grain.
3. Implement baseline Real yield and USD monthly regression and candidate Quantity/valuation decomposition with lag-safe panel with identical feasible states and cost assumptions. Advanced alternative: Mixed-frequency latent flow model with country reporting uncertainty; only proceed if ablation warrants complexity.
4. Replay/evaluate on rolling chronological holdouts; stress Valuation methods differ, swaps and reclassification, missing official reporters; changes not necessarily market purchases.
5. Decision review: Out-of-sample RMSE, calibration, net-cost simulation; ≥5% RMSE improvement; publication-delay placebo.
Proposed functions load_asof(cutoff), normalize(rows), baseline(state), candidate(state), compare(results). Use numpy,statsmodels,pymc,polars. Map source/clock→REQ-001; comparator→REQ-002; model→REQ-003; metrics→REQ-004; immutable provenance→NFR-001. Inference stays read-only; reviewer approves any later shadow integration.
