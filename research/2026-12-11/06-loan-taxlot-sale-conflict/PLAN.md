# PLAN — Lendable Tax-Lot Sale Conflict Allocator
Proposed for US taxable institutional portfolios. No implementation yet.
1. Adapter: account × lot × security: cost basis, holding period, on-loan quantity, availability, sale instruction, approved tax policy; preserve original records and create immutable availability timestamp. At approved sale instruction; use only predecision lot and loan states; no future gains or final recall confirmation.
2. Normalize identifiers, units and missing fields; reject clock or entitlement failures. Create synthetic fixture matching the stated grain.
3. Implement baseline Highest eligible basis lot first and candidate Mixed-integer cost-aware lot selector with identical feasible states and cost assumptions. Advanced alternative: Scenario stochastic recourse for return timing, tax consequences and replacement; only proceed if ablation warrants complexity.
4. Replay/evaluate on rolling chronological holdouts; stress Wash-sale interaction, unobserved other accounts, fungible securities versus bookkeeping lot assignment; no automatic tax certification.
5. Decision review: Net modeled cost, settlement misses, tax-rule violations; ≥5% reduction and zero seeded eligibility breaches.
Proposed functions load_asof(cutoff), normalize(rows), baseline(state), candidate(state), compare(results). Use ortools,highspy,polars,decimal. Map source/clock→REQ-001; comparator→REQ-002; model→REQ-003; metrics→REQ-004; immutable provenance→NFR-001. Inference stays read-only; reviewer approves any later shadow integration.
