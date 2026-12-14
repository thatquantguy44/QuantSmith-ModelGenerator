# TASKS — Custody Account Inventory Fragmentation Shadow Price
A — Securities finance | US and EU custody | ID 02
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

| Task | Work | Trace and done criteria | Status |
|---|---|---|---|
| T01 | Verify rights and fields: account/security balance, permitted transfer path, cutoff, settlement confirmation and obligation; as-of before daily transfer window. | REQ-01; approved schema and clock | BLOCKED: access not verified |
| T02 | Build synthetic case: same CUSIP in segregated account; late transfer | NFR-01/AC-01; expected output and time tests | Not started |
| T03 | Implement aggregate security FIFO with reactive transfer | REQ-02/AC-02; independent economics | Not started |
| T04 | Build time-expanded min-cost flow; ablate robust multi-period flow with uncertain settlement duration | REQ-03; versioned reproducibility | BLOCKED: baseline and data |
| T05 | Holdout: ≥10% net cost reduction; no unauthorized transfers or new misses | REQ-04/AC-03; metric and uncertainty | BLOCKED: no empirical dataset |
| T06 | Validate account segregation and collateral rights cannot be inferred and rights | NFR-02/AC-04; independent signoff | BLOCKED: no implementation |
Test names proposed: test_custody_fragmentation_shadow_price_asof, test_custody_fragmentation_shadow_price_negative, test_custody_fragmentation_shadow_price_baseline, test_custody_fragmentation_shadow_price_gate. No tests run.
