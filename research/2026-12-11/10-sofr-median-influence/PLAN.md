# PLAN — SOFR Volume-Median Influence and Clearing-Mix Sensitivity
Proposed for US Treasury repo benchmark risk. No implementation yet.
1. Adapter: business day × rate percentile: published SOFR quantiles/volume; optional eligible transaction rates/weights; preserve original records and create immutable availability timestamp. After actual benchmark release; freeze vintage and model next release; no intraday assumption.
2. Normalize identifiers, units and missing fields; reject clock or entitlement failures. Create synthetic fixture matching the stated grain.
3. Implement baseline Persistence and trailing median move and candidate Partial-identification bounds using published quantiles with identical feasible states and cost assumptions. Advanced alternative: Weighted empirical CDF perturbation on authorized eligible trades; only proceed if ablation warrants complexity.
4. Replay/evaluate on rolling chronological holdouts; stress Quantile interpolation not identified; compositional filtering, unknown G, benchmark revisions; compare wide honest bounds.
5. Decision review: Interval coverage at least 90% for nominal 90% bands and ≥10% lower interval score vs baseline; no claim of exact influence with aggregates.
Proposed functions load_asof(cutoff), normalize(rows), baseline(state), candidate(state), compare(results). Use numpy,scipy,polars,statsmodels. Map source/clock→REQ-001; comparator→REQ-002; model→REQ-003; metrics→REQ-004; immutable provenance→NFR-001. Inference stays read-only; reviewer approves any later shadow integration.
