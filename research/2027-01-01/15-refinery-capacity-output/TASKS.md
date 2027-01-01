# TASKS — US refinery capacity denominator and product-yield risk
B — Domestic/global quant | US energy commodities and equities | 15 | DESIGN ONLY — implementation/empirical validation BLOCKED.

- [ ] BLOCKED T15.1 / REQ-03: acquire source snapshots and rights for PADD, capacity_vintage, utilization, input_bpd, product_output, publication_ts; done when original publication dates, coverage and hashes independently checked. Public source links only in SOURCES.
- [ ] BLOCKED T15.2 / REQ-02: implement refinery_yield math; done when exact hand-calculated synthetic fixture and boundary tests pass: Latest capacity denominator, future output, processing gain mishandling.
- [ ] BLOCKED T15.3 / NFR-01: inject post-decision records and duplicate versions; done when both rejected and earlier replay unchanged.
- [ ] BLOCKED T15.4 / AC-01: implement Utilization-only seasonal regression and Capacity × utilization × yield bridge; done when identical eligible decision sets, time split and economic costs recorded.
- [ ] BLOCKED T15.5 / AC-01: independent validator checks 10% lower four-week distillate output MAE; secondary crack hedge only after cost test; done only after shadow review and signed approval. No code/tests run.
