# TASKS — Shared collateral liquidation depth budget
A — Securities finance | US corporate bond repo | 07 | DESIGN ONLY — implementation/empirical validation BLOCKED.

- [ ] BLOCKED T07.1 / REQ-03: acquire source snapshots and rights for scenario_id, bond_id, depth_bucket, holdings_by_netting_set, liquidation_deadline, spread, recovery; done when original publication dates, coverage and hashes independently checked. Public source links only in SOURCES.
- [ ] BLOCKED T07.2 / REQ-02: implement joint_depth math; done when exact hand-calculated synthetic fixture and boundary tests pass: Survivorship of liquid issues; double-counting dealer quotes; unrealizable fills.
- [ ] BLOCKED T07.3 / NFR-01: inject post-decision records and duplicate versions; done when both rejected and earlier replay unchanged.
- [ ] BLOCKED T07.4 / AC-01: implement Independent per-netting-set liquidation haircut and Joint convex liquidation optimizer; done when identical eligible decision sets, time split and economic costs recorded.
- [ ] BLOCKED T07.5 / AC-01: independent validator checks 10% lower stressed closeout loss forecast MAE with zero aggregate depth violations; done only after shadow review and signed approval. No code/tests run.
