# PLAN — Settlement-Aware SFT Principal Accrual Reconstruction
Proposed for US/EU repo and equity lending. No implementation yet.
1. Adapter: trade ID × settlement leg × day: signed cash, quantities, contractual accrual start/end basis, correction versions, rate and invoice; preserve original records and create immutable availability timestamp. At daily close use confirmed events and approved terms recorded before close; later correction produces a new version.
2. Normalize identifiers, units and missing fields; reject clock or entitlement failures. Create synthetic fixture matching the stated grain.
3. Implement baseline Booked notional times daily rate and candidate Event-sourced decimal accrual ledger with identical feasible states and cost assumptions. Advanced alternative: SMT-checked conservation and independent reference calculator; only proceed if ablation warrants complexity.
4. Replay/evaluate on rolling chronological holdouts; stress Partial start, reversed payment, failed end leg, contractual trade-date exception; do not assume settled basis always applies.
5. Decision review: Dollar MAE and exception precision; ≥25% lower adjudicated absolute error and 100% seeded principal errors detected.
Proposed functions load_asof(cutoff), normalize(rows), baseline(state), candidate(state), compare(results). Use decimal,polars,duckdb,hypothesis,z3. Map source/clock→REQ-001; comparator→REQ-002; model→REQ-003; metrics→REQ-004; immutable provenance→NFR-001. Inference stays read-only; reviewer approves any later shadow integration.
