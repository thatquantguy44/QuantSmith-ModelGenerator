# TASKS — Concurrent SFT RFQ credit reservation races
A — Securities finance | US repo and stock loan | 10 | DESIGN ONLY — implementation/empirical validation BLOCKED.

- [ ] BLOCKED T10.1 / REQ-03: acquire source snapshots and rights for credit_scope, quote_id, expiry_ts, exposure_delta, reservation_status, event_version, limit_version; done when original publication dates, coverage and hashes independently checked. Public source links only in SOURCES.
- [ ] BLOCKED T10.2 / REQ-02: implement credit_reservations math; done when exact hand-calculated synthetic fixture and boundary tests pass: Counting accepted trades and reserved quote twice; out-of-order acknowledgements; quote cancellation not final.
- [ ] BLOCKED T10.3 / NFR-01: inject post-decision records and duplicate versions; done when both rejected and earlier replay unchanged.
- [ ] BLOCKED T10.4 / AC-01: implement Independent pre-trade snapshot check and Serializable reservation state machine and race replay; done when identical eligible decision sets, time split and economic costs recorded.
- [ ] BLOCKED T10.5 / AC-01: independent validator checks Zero seeded limit overshoots; 20% fewer false rejections at no increased actual limit breaches; synthetic p99 <100 ms target; done only after shadow review and signed approval. No code/tests run.
