# PLAN — US Corporate Bond Covenant Amendment Risk
Proposed for US corporate credit. No implementation yet.
1. Adapter: issuer × issue × indenture version: executed/amended documents, filing timestamps, approved clause taxonomy, credit events; preserve original records and create immutable availability timestamp. At filed amendment timestamp and independently approved mapping; future agreement or outcome excluded.
2. Normalize identifiers, units and missing fields; reject clock or entitlement failures. Create synthetic fixture matching the stated grain.
3. Implement baseline Rating/leverage logistic and candidate Clause-difference extraction + hierarchical hazard with identical feasible states and cost assumptions. Advanced alternative: Competing-risk survival with partial identification of ambiguous clauses; only proceed if ablation warrants complexity.
4. Replay/evaluate on rolling chronological holdouts; stress Amendments endogenous to distress; missing exhibits and applicability, legal uncertainty; avoid causal claim.
5. Decision review: Brier, calibration, ≥98% clause evidence precision; ≥10% Brier gain and no unsupported clause classification.
Proposed functions load_asof(cutoff), normalize(rows), baseline(state), candidate(state), compare(results). Use pydantic,polars,lifelines,statsmodels. Map source/clock→REQ-001; comparator→REQ-002; model→REQ-003; metrics→REQ-004; immutable provenance→NFR-001. Inference stays read-only; reviewer approves any later shadow integration.
