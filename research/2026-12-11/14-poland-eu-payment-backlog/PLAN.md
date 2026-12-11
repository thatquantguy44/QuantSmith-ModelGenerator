# PLAN — Poland EU Recovery Disbursement to Construction Backlog
Proposed for Poland, Central European infrastructure equities. No implementation yet.
1. Adapter: project/milestone × dated decision × issuer: payment request, authorization, actual disbursement, award, backlog, EUR/PLN; preserve original records and create immutable availability timestamp. At publication of official decision; do not treat approval as cash receipt.
2. Normalize identifiers, units and missing fields; reject clock or entitlement failures. Create synthetic fixture matching the stated grain.
3. Implement baseline Announced national program total plus lagged backlog and candidate Multi-state milestone ledger and distributed lag panel with identical feasible states and cost assumptions. Advanced alternative: Hierarchical project-to-firm exposure intervals and matched event study; only proceed if ablation warrants complexity.
4. Replay/evaluate on rolling chronological holdouts; stress No reliable allocation to specific company; avoid double counting amendments; staggered macro confounding.
5. Decision review: Backlog MAE, evidence-state precision ≥98%; ≥10% MAE improvement across issuer holdouts.
Proposed functions load_asof(cutoff), normalize(rows), baseline(state), candidate(state), compare(results). Use duckdb,pydantic,polars,statsmodels. Map source/clock→REQ-001; comparator→REQ-002; model→REQ-003; metrics→REQ-004; immutable provenance→NFR-001. Inference stays read-only; reviewer approves any later shadow integration.
