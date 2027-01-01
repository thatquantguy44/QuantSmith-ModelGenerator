# TASKS — Brazil earmarked credit and bank monetary pass-through
B — Domestic/global quant | Brazil bank equities and rates | 20 | DESIGN ONLY — implementation/empirical validation BLOCKED.

- [ ] BLOCKED T20.1 / REQ-03: acquire source snapshots and rights for bank_id, credit_type, outstanding_balance, origination_rate, liability_mix, release_ts, NII; done when original publication dates, coverage and hashes independently checked. Public source links only in SOURCES.
- [ ] BLOCKED T20.2 / REQ-02: implement earmarked_beta math; done when exact hand-calculated synthetic fixture and boundary tests pass: Origination rate not portfolio yield; composition effects; missing exited banks.
- [ ] BLOCKED T20.3 / NFR-01: inject post-decision records and duplicate versions; done when both rejected and earlier replay unchanged.
- [ ] BLOCKED T20.4 / AC-01: implement Single bank-wide policy-rate beta and Segmented distributed lag with fixed exposure weights; done when identical eligible decision sets, time split and economic costs recorded.
- [ ] BLOCKED T20.5 / AC-01: independent validator checks 10% lower next-quarter bank NII MAE; stable out-of-bank and policy-regime holdouts; done only after shadow review and signed approval. No code/tests run.
