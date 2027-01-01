# TASKS — BOJ SLF consecutive-use ceiling and scarcity
A — Securities finance | Japan government bond repo | 06 | DESIGN ONLY — implementation/empirical validation BLOCKED.

- [ ] BLOCKED T06.1 / REQ-03: acquire source snapshots and rights for issue_id, public_operation_date, accepted_qty, rule_version, publication_ts, specific_repo_rate; done when original publication dates, coverage and hashes independently checked. Public source links only in SOURCES.
- [ ] BLOCKED T06.2 / REQ-02: implement slf_cap math; done when exact hand-calculated synthetic fixture and boundary tests pass: Treating public issue run as individual participant run; policy endogeneity; exempt rolls.
- [ ] BLOCKED T06.3 / NFR-01: inject post-decision records and duplicate versions; done when both rejected and earlier replay unchanged.
- [ ] BLOCKED T06.4 / AC-01: implement Lagged specialness and aggregate SLF amount and Policy-versioned panel quantile model; done when identical eligible decision sets, time split and economic costs recorded.
- [ ] BLOCKED T06.5 / AC-01: independent validator checks 10% lower five-session pinball loss; stable across issue holdouts; no causal claim absent identification; done only after shadow review and signed approval. No code/tests run.
