# TASKS — ETF Collateral Look-Through Issuer Concentration
A — Securities finance | US and European noncash collateral | ID 03
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

| Task | Work | Trace and done criteria | Status |
|---|---|---|---|
| T01 | Verify rights and fields: fund holding vintage and disclosure time, collateral lots, issuer mapping, approved limits; decide before acceptance; stale holdings remain intervals. | REQ-01; approved schema and clock | BLOCKED: access not verified |
| T02 | Build synthetic case: two ETFs share issuer; unknown residual all in capped issuer | NFR-01/AC-01; expected output and time tests | Not started |
| T03 | Implement direct instrument issuer classification | REQ-02/AC-02; independent economics | Not started |
| T04 | Build sparse exposure matrix with missing-weight bounds; ablate robust linear program across uncertain holdings | REQ-03; versioned reproducibility | BLOCKED: baseline and data |
| T05 | Holdout: 100% seeded breach recall; ≥15% fewer false positives; reconcile weights | REQ-04/AC-03; metric and uncertainty | BLOCKED: no empirical dataset |
| T06 | Validate fund holdings lag, derivatives and cash complicate look-through and rights | NFR-02/AC-04; independent signoff | BLOCKED: no implementation |
Test names proposed: test_etf_collateral_lookthrough_asof, test_etf_collateral_lookthrough_negative, test_etf_collateral_lookthrough_baseline, test_etf_collateral_lookthrough_gate. No tests run.
