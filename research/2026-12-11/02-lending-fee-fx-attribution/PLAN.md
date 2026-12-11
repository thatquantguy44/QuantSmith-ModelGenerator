# PLAN — Securities-Lending Fee Currency Translation Attribution
Proposed for USD/EUR/GBP/JPY global stock loan. No implementation yet.
1. Adapter: loan × currency × day: local accrual, reporting FX source, conversion policy, booking and corrections; preserve original records and create immutable availability timestamp. At daily reporting cut use only rates actually published/approved; later FX fixes create new snapshots.
2. Normalize identifiers, units and missing fields; reject clock or entitlement failures. Create synthetic fixture matching the stated grain.
3. Implement baseline Compare USD revenue day-over-day and candidate Decimal exact decomposition with separately reported interaction with identical feasible states and cost assumptions. Advanced alternative: Symmetric Shapley decomposition of quantity, fee, price and FX with versioned rate lineage; only proceed if ablation warrants complexity.
4. Replay/evaluate on rolling chronological holdouts; stress Inverse currency quote, mismatched timezone, rounded values, holiday carry; ECB reference is not a fill.
5. Decision review: Residual dollars and exception precision; ≥90% residual reduction, exact synthetic identity to cent.
Proposed functions load_asof(cutoff), normalize(rows), baseline(state), candidate(state), compare(results). Use decimal,polars,duckdb,hypothesis. Map source/clock→REQ-001; comparator→REQ-002; model→REQ-003; metrics→REQ-004; immutable provenance→NFR-001. Inference stays read-only; reviewer approves any later shadow integration.
