# TASKS — Remittance fee wedge and recipient-currency cash receipts
B — Domestic/global quant | Emerging-market FX, Mexico/Central America | 16 | DESIGN ONLY — implementation/empirical validation BLOCKED.

- [ ] BLOCKED T16.1 / REQ-03: acquire source snapshots and rights for corridor, survey_quote_date, release_ts, cost_component, flow, fx, fee_incidence; done when original publication dates, coverage and hashes independently checked. Public source links only in SOURCES.
- [ ] BLOCKED T16.2 / REQ-02: implement remit_wedge math; done when exact hand-calculated synthetic fixture and boundary tests pass: Survey quote not transaction; official flows may already net costs; route selection.
- [ ] BLOCKED T16.3 / NFR-01: inject post-decision records and duplicate versions; done when both rejected and earlier replay unchanged.
- [ ] BLOCKED T16.4 / AC-01: implement Gross flows, seasonality and FX and Corridor-weighted cost scenario regression; done when identical eligible decision sets, time split and economic costs recorded.
- [ ] BLOCKED T16.5 / AC-01: independent validator checks 10% lower next-quarter comparable net-receipt forecast MAE; if target unavailable stop, no tradable FX claim; done only after shadow review and signed approval. No code/tests run.
