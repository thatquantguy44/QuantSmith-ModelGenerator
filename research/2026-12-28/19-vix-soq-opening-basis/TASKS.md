# VIX settlement SOQ versus opening-index hedge basis

Q27-19 | B — Domestic & Global Markets | US volatility derivatives

- [ ] T1 / REQ-Q27-19-02 — BLOCKED: obtain and document coverage/rights for Timestamped SPX options, VIX futures, auction order and opening quote histories; verify Cboe publishes settlement series and methodology; executable pre-auction option quotes remain licensed. and clock Before settlement auction order cutoff; SOQ and ordinary open are later outcomes. DoD: source manifest and sample field lineage independently reviewed.
- [ ] T2 / AC-Q27-19-02 — BLOCKED: implement as-of adapter; test Using opening constituents or final strike set not observable at decision; expiries missing. DoD: future rows rejected and historical population preserved.
- [ ] T3 / REQ-Q27-19-01 — BLOCKED: implement Previous close or ordinary opening VIX forecast and synthetic golden outcomes for b_t=SOQ_t-VIX_open,t; Q_tau(b_t|X_pre)=a+b*X_pre; X pre-settlement option quote coverage/spreads and term structure; hedge x minimizes E[(L_s-x H_s)^2]+c|x| subject to approved positions and margin. Settlement prices labels only. DoD: independently replicated baseline.
- [ ] T4 / REQ-Q27-19-03 — BLOCKED: implement Pre-auction quantile basis model and negative fixture: A delayed opening option may not have a pre-auction executable price; abstain instead of forward fill. DoD: fail-closed test and typed output.
- [ ] T5 / AC-Q27-19-01 — BLOCKED: run untouched comparison; 10% lower settlement basis pinball loss; cost-adjusted hedge RMSE improvement at equal margin. DoD: signed metrics report with intervals, capacity and costs.
- [ ] T6 / NFR-Q27-19-01 — BLOCKED: benchmark and shadow; High; licensed intraday data needed. DoD: reviewed logs, rollback and explicit human approval.
No executable task has been completed; these are design tasks.
