# TASKS — Open repo asymmetric notice-option pricing
A — Securities finance | US/UK repo | 01 | DESIGN ONLY — implementation/empirical validation BLOCKED.

- [ ] BLOCKED T01.1 / REQ-03: acquire source snapshots and rights for trade_id, notice_days_by_party, quote_at, termination_notice_at, cash_due_at, replacement_rate; done when original publication dates, coverage and hashes independently checked. Public source links only in SOURCES.
- [ ] BLOCKED T01.2 / REQ-02: implement notice_hazard math; done when exact hand-calculated synthetic fixture and boundary tests pass: Informative termination; counterfactual quote selection; do not infer absent notice as perpetual maturity.
- [ ] BLOCKED T01.3 / NFR-01: inject post-decision records and duplicate versions; done when both rejected and earlier replay unchanged.
- [ ] BLOCKED T01.4 / AC-01: implement Cheapest quoted rate and Competing-risk termination hazard plus cash-ladder simulation; done when identical eligible decision sets, time split and economic costs recorded.
- [ ] BLOCKED T01.5 / AC-01: independent validator checks 5% lower realized or defensibly replayed all-in funding cost; no extra missed cash needs; done only after shadow review and signed approval. No code/tests run.
