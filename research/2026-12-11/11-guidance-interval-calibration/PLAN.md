# PLAN — US Earnings Guidance Interval Calibration
Proposed for US listed equities. No implementation yet.
1. Adapter: issuer × metric × filing accession: guidance range, basis, fiscal period, release time, subsequent first reported outcome; preserve original records and create immutable availability timestamp. After first verified public guidance; corrections become new events; outcome never input.
2. Normalize identifiers, units and missing fields; reject clock or entitlement failures. Create synthetic fixture matching the stated grain.
3. Implement baseline Unadjusted guidance endpoints with stated nominal calibration assumption and candidate Hierarchical conformal calibration stratified by metric and horizon with identical feasible states and cost assumptions. Advanced alternative: Distributional regression with selective prediction and revision hazard; only proceed if ablation warrants complexity.
4. Replay/evaluate on rolling chronological holdouts; stress Non-GAAP definition changes, selective guidance and withdrawn guidance, fiscal periods; include delistings.
5. Decision review: Interval score, empirical coverage, extraction precision ≥98%; ≥10% score improvement at ≥70% eligible coverage.
Proposed functions load_asof(cutoff), normalize(rows), baseline(state), candidate(state), compare(results). Use pydantic,polars,scikit-learn,statsmodels. Map source/clock→REQ-001; comparator→REQ-002; model→REQ-003; metrics→REQ-004; immutable provenance→NFR-001. Inference stays read-only; reviewer approves any later shadow integration.
