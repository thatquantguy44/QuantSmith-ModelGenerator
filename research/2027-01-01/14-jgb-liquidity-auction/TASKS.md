# TASKS — JGB liquidity-enhancement auction off-the-run liquidity
B — Domestic/global quant | Japan rates | 14 | DESIGN ONLY — implementation/empirical validation BLOCKED.

- [ ] BLOCKED T14.1 / REQ-03: acquire source snapshots and rights for JGB_issue, auction_bucket, announced_size, awarded_face, result_ts, float, bid_ask; done when original publication dates, coverage and hashes independently checked. Public source links only in SOURCES.
- [ ] BLOCKED T14.2 / REQ-02: implement jgb_liquidity math; done when exact hand-calculated synthetic fixture and boundary tests pass: Endogenous targeting of illiquid bonds; missing quote days; future float.
- [ ] BLOCKED T14.3 / NFR-01: inject post-decision records and duplicate versions; done when both rejected and earlier replay unchanged.
- [ ] BLOCKED T14.4 / AC-01: implement Age, duration and lagged liquidity and Matched event panel and local projections; done when identical eligible decision sets, time split and economic costs recorded.
- [ ] BLOCKED T14.5 / AC-01: independent validator checks 10% lower five-session spread MAE; causal interpretation requires pretrend and allocation identification; done only after shadow review and signed approval. No code/tests run.
