# PLAN — Turkey IAS 29 Monetary Gain/Loss Comparability
Proposed for Turkey and international IFRS equity investors. No implementation yet.
1. Adapter: issuer × fiscal period × filing version: inflation indices, restated line items, monetary result, cash flow, functional currency; preserve original records and create immutable availability timestamp. After official filing and index release; prior vintages remain unchanged.
2. Normalize identifiers, units and missing fields; reject clock or entitlement failures. Create synthetic fixture matching the stated grain.
3. Implement baseline Reported nominal/raw margin ranking and candidate Accounting normalization with reconciliation and abstention with identical feasible states and cost assumptions. Advanced alternative: Measurement-error panel with uncertain exposure to monetary assets; only proceed if ablation warrants complexity.
4. Replay/evaluate on rolling chronological holdouts; stress Applying restatement twice, functional currency mismatch, IFRS changes; missing disclosed index or policy means block.
5. Decision review: Reconciliation residual and cash-flow MAE; ≥98% extraction precision, ≥10% MAE improvement at ≥60% coverage.
Proposed functions load_asof(cutoff), normalize(rows), baseline(state), candidate(state), compare(results). Use decimal,pydantic,duckdb,statsmodels. Map source/clock→REQ-001; comparator→REQ-002; model→REQ-003; metrics→REQ-004; immutable provenance→NFR-001. Inference stays read-only; reviewer approves any later shadow integration.
