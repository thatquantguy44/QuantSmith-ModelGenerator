# PLAN — Loan Minimum-Fee and Invoice Aggregation Assurance
Proposed for Global agent securities lending. No implementation yet.
1. Adapter: invoice group × contract × loan line: accruals, currency, group key, minimum fee, rounding convention, amendments; preserve original records and create immutable availability timestamp. At invoice generation using effective approved schedule known by cutoff.
2. Normalize identifiers, units and missing fields; reject clock or entitlement failures. Create synthetic fixture matching the stated grain.
3. Implement baseline Round each line and sum and candidate Decimal contractual grouping evaluator with identical feasible states and cost assumptions. Advanced alternative: Symbolic equivalence tests across tiers, minima and credit notes; only proceed if ablation warrants complexity.
4. Replay/evaluate on rolling chronological holdouts; stress Minimum may not apply to credits, netting or all counterparties; missing schedule means abstain.
5. Decision review: Adjustment dollar MAE, exact cent matches; ≥20% fewer verified errors and all seeded boundary cases caught.
Proposed functions load_asof(cutoff), normalize(rows), baseline(state), candidate(state), compare(results). Use decimal,duckdb,hypothesis,z3. Map source/clock→REQ-001; comparator→REQ-002; model→REQ-003; metrics→REQ-004; immutable provenance→NFR-001. Inference stays read-only; reviewer approves any later shadow integration.
