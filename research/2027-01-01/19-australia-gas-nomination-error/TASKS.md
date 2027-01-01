# TASKS — Australia gas nomination-to-flow imbalance
B — Domestic/global quant | Australian energy markets | 19 | DESIGN ONLY — implementation/empirical validation BLOCKED.

- [ ] BLOCKED T19.1 / REQ-03: acquire source snapshots and rights for facility_id, gas_day, nomination_vintage, published_at, actual_flow, direction, capacity; done when original publication dates, coverage and hashes independently checked. Public source links only in SOURCES.
- [ ] BLOCKED T19.2 / REQ-02: implement gas_imbalance math; done when exact hand-calculated synthetic fixture and boundary tests pass: Historical overwrites, changing nominations, outage notices after decision.
- [ ] BLOCKED T19.3 / NFR-01: inject post-decision records and duplicate versions; done when both rejected and earlier replay unchanged.
- [ ] BLOCKED T19.4 / AC-01: implement Historical seasonal absolute deviation and Vintage-aligned quantile imbalance model; done when identical eligible decision sets, time split and economic costs recorded.
- [ ] BLOCKED T19.5 / AC-01: independent validator checks 10% lower next-day pinball loss; 5% lower modeled imbalance cost with zero capacity violations; done only after shadow review and signed approval. No code/tests run.
