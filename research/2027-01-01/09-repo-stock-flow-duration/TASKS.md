# TASKS — Repo outstanding-to-turnover dwell-time bounds
A — Securities finance | European repo | 09 | DESIGN ONLY — implementation/empirical validation BLOCKED.

- [ ] BLOCKED T09.1 / REQ-03: acquire source snapshots and rights for sample_id, snapshot_date, stock, flow_window, entry_turnover, side_basis, release_date, tenor; done when original publication dates, coverage and hashes independently checked. Public source links only in SOURCES.
- [ ] BLOCKED T09.2 / REQ-02: implement dwell_bounds math; done when exact hand-calculated synthetic fixture and boundary tests pass: Double-counted repos, unmatched sample, estimated turnover, renewal counted as new entry.
- [ ] BLOCKED T09.3 / NFR-01: inject post-decision records and duplicate versions; done when both rejected and earlier replay unchanged.
- [ ] BLOCKED T09.4 / AC-01: implement Raw snapshot stock/average turnover ratio and Interval Little-law accounting with coverage flags; done when identical eligible decision sets, time split and economic costs recorded.
- [ ] BLOCKED T09.5 / AC-01: independent validator checks 90% synthetic interval coverage and 10% better interval score than naive ratio; no marketwide point estimate when scopes differ; done only after shadow review and signed approval. No code/tests run.
