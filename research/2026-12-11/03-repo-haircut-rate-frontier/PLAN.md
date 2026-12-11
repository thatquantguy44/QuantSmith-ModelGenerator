# PLAN — Repo Haircut–Rate Joint Quote Frontier
Proposed for US Treasury bilateral repo. No implementation yet.
1. Adapter: RFQ × simultaneous quote pair: cash, collateral value, haircut convention, executable rate, term, fees, risk terms; preserve original records and create immutable availability timestamp. Before quote expiry; only alternatives executable at identical decision time.
2. Normalize identifiers, units and missing fields; reject clock or entitlement failures. Create synthetic fixture matching the stated grain.
3. Implement baseline Lowest eligible rate and candidate Cost-normalized Pareto frontier with identical feasible states and cost assumptions. Advanced alternative: Hierarchical joint offer surface with constrained stochastic choice and uncertainty bounds; only proceed if ablation warrants complexity.
4. Replay/evaluate on rolling chronological holdouts; stress Negative haircut or alternative convention, expired quote, package/netting confounding; reject invalid conversion.
5. Decision review: Net cost per cash dollar, quote coverage; ≥5% improvement, no higher approved risk or legal violations.
Proposed functions load_asof(cutoff), normalize(rows), baseline(state), candidate(state), compare(results). Use numpy,scipy,cvxpy,polars. Map source/clock→REQ-001; comparator→REQ-002; model→REQ-003; metrics→REQ-004; immutable provenance→NFR-001. Inference stays read-only; reviewer approves any later shadow integration.
