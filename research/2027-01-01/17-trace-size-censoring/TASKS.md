# TASKS — TRACE capped trade-size liquidity inference
B — Domestic/global quant | US corporate bond execution | 17 | DESIGN ONLY — implementation/empirical validation BLOCKED.

- [ ] BLOCKED T17.1 / REQ-03: acquire source snapshots and rights for bond_id, execution_ts, dissemination_ts, cap_rule, displayed_par, corrected_flag, licensed_uncapped_par; done when original publication dates, coverage and hashes independently checked. Public source links only in SOURCES.
- [ ] BLOCKED T17.2 / REQ-02: implement trace_censor math; done when exact hand-calculated synthetic fixture and boundary tests pass: Using later uncapped volume as feature; cancellations; changed thresholds; print ≠ order depth.
- [ ] BLOCKED T17.3 / NFR-01: inject post-decision records and duplicate versions; done when both rejected and earlier replay unchanged.
- [ ] BLOCKED T17.4 / AC-01: implement Treat displayed size as exact and Right-censored size distribution plus impact regression; done when identical eligible decision sets, time split and economic costs recorded.
- [ ] BLOCKED T17.5 / AC-01: independent validator checks 10% lower size distribution CRPS on licensed uncapped holdout; 5% lower cost in defensible replay at fill noninferiority 2 pp; done only after shadow review and signed approval. No code/tests run.
