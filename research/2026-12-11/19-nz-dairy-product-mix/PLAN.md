# PLAN — New Zealand Dairy Auction Product-Mix and NZD Risk
Proposed for New Zealand dairy exporters, NZD and commodities. No implementation yet.
1. Adapter: auction event × product × delivery period: product price, supply/volume, timestamp, historical basket, FX; preserve original records and create immutable availability timestamp. At published event results, next executable market session; weights pre-event and never contemporaneous sold mix.
2. Normalize identifiers, units and missing fields; reject clock or entitlement failures. Create synthetic fixture matching the stated grain.
3. Implement baseline Headline GDT index change + FX persistence and candidate Fixed-basket distributed lag with identical feasible states and cost assumptions. Advanced alternative: Hierarchical product/tenor state-space with composition uncertainty; only proceed if ablation warrants complexity.
4. Replay/evaluate on rolling chronological holdouts; stress Selection of traded products, contract month changes, FX reaction before result access; no fill claim.
5. Decision review: NZD volatility/revenue forecast MAE, net hedge cost; ≥10% improvement across held-out events.
Proposed functions load_asof(cutoff), normalize(rows), baseline(state), candidate(state), compare(results). Use polars,statsmodels,pymc. Map source/clock→REQ-001; comparator→REQ-002; model→REQ-003; metrics→REQ-004; immutable provenance→NFR-001. Inference stays read-only; reviewer approves any later shadow integration.
