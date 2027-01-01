# TASKS — Amortizing agency MBS loan fee base
A — Securities finance | US agency MBS securities lending | 05 | DESIGN ONLY — implementation/empirical validation BLOCKED.

- [ ] BLOCKED T05.1 / REQ-03: acquire source snapshots and rights for pool_id, original_face, factor_version, published_at, effective_date, quote_basis, fee, accrual_basis; done when original publication dates, coverage and hashes independently checked. Public source links only in SOURCES.
- [ ] BLOCKED T05.2 / REQ-02: implement factor_fee math; done when exact hand-calculated synthetic fixture and boundary tests pass: Latest factor backfill; price already factor adjusted; missing zero-balance pools.
- [ ] BLOCKED T05.3 / NFR-01: inject post-decision records and duplicate versions; done when both rejected and earlier replay unchanged.
- [ ] BLOCKED T05.4 / AC-01: implement Static original face fee base and Decimal factor-vintage accrual ledger; done when identical eligible decision sets, time split and economic costs recorded.
- [ ] BLOCKED T05.5 / AC-01: independent validator checks 100% seeded convention errors caught and ≥25% lower adjudicated absolute fee error; cent-level reconciliation; done only after shadow review and signed approval. No code/tests run.
