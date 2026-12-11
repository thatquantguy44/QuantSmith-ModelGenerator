# PLAN — Philippines Remittance Origin Mix and PHP Risk
Proposed for Philippines and major remittance-origin economies. No implementation yet.
1. Adapter: country/source × reference month: BSP USD remittances, published time, source exchange rates, local FX; preserve original records and create immutable availability timestamp. At observed public monthly release, forecast following 30 days; not the reference month.
2. Normalize identifiers, units and missing fields; reject clock or entitlement failures. Create synthetic fixture matching the stated grain.
3. Implement baseline AR seasonal PHP volatility and candidate Origin-weighted distributed lag with identical feasible states and cost assumptions. Advanced alternative: Mixed-frequency hierarchical state-space with routing and conversion uncertainty; only proceed if ablation warrants complexity.
4. Replay/evaluate on rolling chronological holdouts; stress Reported sending countries may be intermediary banks; USD denomination need not equal source currency; apply zero/missing handling.
5. Decision review: Volatility MAE, calibration and FX hedge RMSE; ≥10% error reduction and stable sign on held-out regimes.
Proposed functions load_asof(cutoff), normalize(rows), baseline(state), candidate(state), compare(results). Use statsmodels,pymc,polars. Map source/clock→REQ-001; comparator→REQ-002; model→REQ-003; metrics→REQ-004; immutable provenance→NFR-001. Inference stays read-only; reviewer approves any later shadow integration.
