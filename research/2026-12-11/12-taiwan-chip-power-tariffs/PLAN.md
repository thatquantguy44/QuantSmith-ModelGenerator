# PLAN — Taiwan Semiconductor Electricity Tariff Pass-Through
Proposed for Taiwan semiconductor foundries and supply chain. No implementation yet.
1. Adapter: issuer × quarter × tariff class: public tariff notices, power consumption/disclosures, revenue, capacity utilization, FX; preserve original records and create immutable availability timestamp. After verified tariff announcement and relevant filing publication; treatment dates separate from implementation.
2. Normalize identifiers, units and missing fields; reject clock or entitlement failures. Create synthetic fixture matching the stated grain.
3. Implement baseline Lagged margin + utilization + FX panel and candidate Exposure-weighted panel with tariff effective-date events with identical feasible states and cost assumptions. Advanced alternative: Partial-identification bounds and causal event study with matched non-exposed peers; only proceed if ablation warrants complexity.
4. Replay/evaluate on rolling chronological holdouts; stress Tariff exposure and electricity intensity often undisclosed, contracts and energy hedges differ, customer price resets.
5. Decision review: Margin MAE, out-of-issuer error; ≥10% improvement and sign stability; no causal claim absent parallel trends.
Proposed functions load_asof(cutoff), normalize(rows), baseline(state), candidate(state), compare(results). Use polars,statsmodels,linearmodels,cvxpy. Map source/clock→REQ-001; comparator→REQ-002; model→REQ-003; metrics→REQ-004; immutable provenance→NFR-001. Inference stays read-only; reviewer approves any later shadow integration.
