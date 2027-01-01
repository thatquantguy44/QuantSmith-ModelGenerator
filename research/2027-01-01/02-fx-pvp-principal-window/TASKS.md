# TASKS — Collateral FX payment-versus-payment principal window
A — Securities finance | Global cross-currency SFT | 02 | DESIGN ONLY — implementation/empirical validation BLOCKED.

- [ ] BLOCKED T02.1 / REQ-03: acquire source snapshots and rights for conversion_id, currency_pair, route, irrevocable_pay_at, final_receipt_at, amount, fee; done when original publication dates, coverage and hashes independently checked. Public source links only in SOURCES.
- [ ] BLOCKED T02.2 / REQ-02: implement principal_window math; done when exact hand-calculated synthetic fixture and boundary tests pass: Using instruction time as finality; assuming all pairs PvP eligible; matched sample selection.
- [ ] BLOCKED T02.3 / NFR-01: inject post-decision records and duplicate versions; done when both rejected and earlier replay unchanged.
- [ ] BLOCKED T02.4 / AC-01: implement Cheapest eligible FX route and Timestamped principal-exposure ledger and route comparison; done when identical eligible decision sets, time split and economic costs recorded.
- [ ] BLOCKED T02.5 / AC-01: independent validator checks 15% lower exposure dollar-hours at ≤2% execution-cost increase; zero unauthorized routes; done only after shadow review and signed approval. No code/tests run.
