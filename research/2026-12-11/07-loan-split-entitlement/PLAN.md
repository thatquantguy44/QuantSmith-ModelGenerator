# PLAN — Stock Split Loan Entitlement Quantity Reconciliation
Proposed for US equity lending. No implementation yet.
1. Adapter: loan × event × allocation: official ratio numerator/denominator, effective date, receipt, entitlement, fractional disposition, corrections; preserve original records and create immutable availability timestamp. At event notice for provisional check; final reconciliation only when confirmed allocation available.
2. Normalize identifiers, units and missing fields; reject clock or entitlement failures. Create synthetic fixture matching the stated grain.
3. Implement baseline Rounded post-split quantity check and candidate Rational-number entitlement ledger with identical feasible states and cost assumptions. Advanced alternative: Property-based multi-event graph with reverse-split and symbol transition replay; only proceed if ablation warrants complexity.
4. Replay/evaluate on rolling chronological holdouts; stress Reverse split, fractional rules differ, late correction, special distributions; do not assume universal rounding.
5. Decision review: 100% seeded mismatches, ≥25% fewer false escalations, zero duplicate claims.
Proposed functions load_asof(cutoff), normalize(rows), baseline(state), candidate(state), compare(results). Use fractions,decimal,polars,hypothesis. Map source/clock→REQ-001; comparator→REQ-002; model→REQ-003; metrics→REQ-004; immutable provenance→NFR-001. Inference stays read-only; reviewer approves any later shadow integration.
