# TASKS — Loaned bond consent-fee entitlement reconciliation
A — Securities finance | US corporate bond lending | 08 | DESIGN ONLY — implementation/empirical validation BLOCKED.

- [ ] BLOCKED T08.1 / REQ-03: acquire source snapshots and rights for bond_id, solicitation_version, record_date, consent_deadline, eligible_face, fee_basis, confirmed_consent_at, cash_received; done when original publication dates, coverage and hashes independently checked. Public source links only in SOURCES.
- [ ] BLOCKED T08.2 / REQ-02: implement consent_ledger math; done when exact hand-calculated synthetic fixture and boundary tests pass: Assuming lender receives issuer fee automatically; revoked consent; post-deadline amendments.
- [ ] BLOCKED T08.3 / NFR-01: inject post-decision records and duplicate versions; done when both rejected and earlier replay unchanged.
- [ ] BLOCKED T08.4 / AC-01: implement Position × announced fee and Evidence-linked conditional claim ledger; done when identical eligible decision sets, time split and economic costs recorded.
- [ ] BLOCKED T08.5 / AC-01: independent validator checks 100% seeded unauthorized claims rejected; 25% fewer false entitlement breaks; done only after shadow review and signed approval. No code/tests run.
