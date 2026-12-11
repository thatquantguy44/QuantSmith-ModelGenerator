# PLAN — Primary-Dealer Receive/Deliver Fail Imbalance Monitor
Proposed for US Treasury and agency funding. No implementation yet.
1. Adapter: week × asset category: cumulative receive/deliver fails, financing volume, release date and revisions; preserve original records and create immutable availability timestamp. First public release after reporting week; forecast next not-yet-published week.
2. Normalize identifiers, units and missing fields; reject clock or entitlement failures. Create synthetic fixture matching the stated grain.
3. Implement baseline Trailing gross fails quantile and candidate Quantile regression with lagged normalized imbalance with identical feasible states and cost assumptions. Advanced alternative: Multivariate state-space regime model with reporting-break indicators; only proceed if ablation warrants complexity.
4. Replay/evaluate on rolling chronological holdouts; stress Fails include outright trades; no inferred dealer identity or causal direction; test category breaks and zero totals.
5. Decision review: Pinball loss, alert precision; ≥10% improvement at same false alert rate.
Proposed functions load_asof(cutoff), normalize(rows), baseline(state), candidate(state), compare(results). Use statsmodels,polars,scipy,duckdb. Map source/clock→REQ-001; comparator→REQ-002; model→REQ-003; metrics→REQ-004; immutable provenance→NFR-001. Inference stays read-only; reviewer approves any later shadow integration.
