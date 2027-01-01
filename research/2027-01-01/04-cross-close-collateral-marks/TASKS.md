# TASKS — Asynchronous collateral close-to-close margin basis
A — Securities finance | US/Asia cross-border repo | 04 | DESIGN ONLY — implementation/empirical validation BLOCKED.

- [ ] BLOCKED T04.1 / REQ-03: acquire source snapshots and rights for instrument_id, close_ts, price, FX_ts, proxy_ticks, official_mark_at, collateral_qty; done when original publication dates, coverage and hashes independently checked. Public source links only in SOURCES.
- [ ] BLOCKED T04.2 / REQ-02: implement async_marks math; done when exact hand-calculated synthetic fixture and boundary tests pass: Future market close leakage; stale FX; proxy hedge error during holidays.
- [ ] BLOCKED T04.3 / NFR-01: inject post-decision records and duplicate versions; done when both rejected and earlier replay unchanged.
- [ ] BLOCKED T04.4 / AC-01: implement Carry last official marks unchanged and As-of proxy-adjusted valuation interval; done when identical eligible decision sets, time split and economic costs recorded.
- [ ] BLOCKED T04.5 / AC-01: independent validator checks 10% lower synchronized mark MAE and 20% fewer false diagnostic alerts; no official margin suppression; done only after shadow review and signed approval. No code/tests run.
