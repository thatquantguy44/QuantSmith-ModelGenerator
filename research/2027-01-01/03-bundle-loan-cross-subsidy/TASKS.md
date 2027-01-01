# TASKS — Securities-loan package cross-subsidy frontier
A — Securities finance | US equities lending | 03 | DESIGN ONLY — implementation/empirical validation BLOCKED.

- [ ] BLOCKED T03.1 / REQ-03: acquire source snapshots and rights for package_id, leg_security, quantity, fee, quote_at, indivisible_flag, eligible_inventory, acceptance; done when original publication dates, coverage and hashes independently checked. Public source links only in SOURCES.
- [ ] BLOCKED T03.2 / REQ-02: implement bundle_solver math; done when exact hand-calculated synthetic fixture and boundary tests pass: Only winning packages observed; invented independent leg fills; selection bias.
- [ ] BLOCKED T03.3 / NFR-01: inject post-decision records and duplicate versions; done when both rejected and earlier replay unchanged.
- [ ] BLOCKED T03.4 / AC-01: implement Accept highest standalone fee opportunities and Set-packing MILP on feasible quoted bundles; done when identical eligible decision sets, time split and economic costs recorded.
- [ ] BLOCKED T03.5 / AC-01: independent validator checks 5% higher net package contribution at same fill rate (within 2 pp), zero capacity violations; done only after shadow review and signed approval. No code/tests run.
