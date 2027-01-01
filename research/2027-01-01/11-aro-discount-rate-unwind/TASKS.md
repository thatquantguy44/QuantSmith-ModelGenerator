# TASKS — Asset retirement obligation discount-rate unwind
B — Domestic/global quant | US energy and industrial credit | 11 | DESIGN ONLY — implementation/empirical validation BLOCKED.

- [ ] BLOCKED T11.1 / REQ-03: acquire source snapshots and rights for CIK, accession, ARO rollforward items, forecast horizon, cash settlement, filing_acceptance; done when original publication dates, coverage and hashes independently checked. Public source links only in SOURCES.
- [ ] BLOCKED T11.2 / REQ-02: implement aro_bridge math; done when exact hand-calculated synthetic fixture and boundary tests pass: Mergers, disposals, classification changes and missing closed issuers; accretion not cash.
- [ ] BLOCKED T11.3 / NFR-01: inject post-decision records and duplicate versions; done when both rejected and earlier replay unchanged.
- [ ] BLOCKED T11.4 / AC-01: implement Lagged total ARO and capital expenditure and Accession-aware liability bridge and panel regression; done when identical eligible decision sets, time split and economic costs recorded.
- [ ] BLOCKED T11.5 / AC-01: independent validator checks 10% lower next-year cash settlement MAE; ≥98% audited extraction precision, ≥60% issuer coverage; done only after shadow review and signed approval. No code/tests run.
