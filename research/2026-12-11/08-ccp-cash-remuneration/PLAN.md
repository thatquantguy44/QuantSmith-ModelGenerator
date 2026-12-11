# PLAN — CCP Cash-Margin Remuneration Opportunity Cost
Proposed for US cleared repo. No implementation yet.
1. Adapter: member × margin account × day: balances, credited rates, value dates, eligible securities, haircuts, treasury rates; preserve original records and create immutable availability timestamp. Before authorized daily collateral decision; only published terms and available balances; reconcile realized credits later.
2. Normalize identifiers, units and missing fields; reject clock or entitlement failures. Create synthetic fixture matching the stated grain.
3. Implement baseline Fixed cash fraction and candidate Linear collateral carry optimization with identical feasible states and cost assumptions. Advanced alternative: Scenario recourse for uncertain crediting schedules and liquidity minima; only proceed if ablation warrants complexity.
4. Replay/evaluate on rolling chronological holdouts; stress Interest treatment varies by account/CCP; do not assume SOFR remuneration or access to all collateral.
5. Decision review: Net carry, credit residual and coverage; ≥5% lower cost, zero coverage breaches.
Proposed functions load_asof(cutoff), normalize(rows), baseline(state), candidate(state), compare(results). Use cvxpy,polars,decimal. Map source/clock→REQ-001; comparator→REQ-002; model→REQ-003; metrics→REQ-004; immutable provenance→NFR-001. Inference stays read-only; reviewer approves any later shadow integration.
