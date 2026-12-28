# Cleared SFT margin parameter-versus-position change attribution

Q27-10 | A — Securities Finance | US/EU cleared securities financing

- [ ] T1 / REQ-Q27-10-02 — BLOCKED: obtain and document coverage/rights for Authorized margin calculator access and market data; verify BIS transparency policy and public repo aggregates; not access to CCP calculator parameters. and clock At margin publication using both archived parameter versions; no future parameter release in forecast. DoD: source manifest and sample field lineage independently reviewed.
- [ ] T2 / AC-Q27-10-02 — BLOCKED: implement as-of adapter; test Current calculator overwrites historical parameters; nonlinear interaction ignored. DoD: future rows rejected and historical population preserved.
- [ ] T3 / REQ-Q27-10-01 — BLOCKED: implement Explain change using notional change only and synthetic golden outcomes for M(P,theta); phi_P=0.5*[M(P1,t0)-M(P0,t0)+M(P1,t1)-M(P0,t1)]; phi_theta=DeltaM-phi_P; P portfolio, theta approved parameter/model version. If counterfactual valuations unavailable return unidentified residual; same units and model scope. DoD: independently replicated baseline.
- [ ] T4 / REQ-Q27-10-03 — BLOCKED: implement Two-factor symmetric attribution and versioned margin adapter and negative fixture: If old model executable unavailable, label residual rather than invent old valuation. DoD: fail-closed test and typed output.
- [ ] T5 / AC-Q27-10-01 — BLOCKED: run untouched comparison; Exact attribution on supported synthetic cases, 10% lower margin-change MAE and 20% fewer unexplained review dollars. DoD: signed metrics report with intervals, capacity and costs.
- [ ] T6 / NFR-Q27-10-01 — BLOCKED: benchmark and shadow; High; calculator permission gate. DoD: reviewed logs, rollback and explicit human approval.
No executable task has been completed; these are design tasks.
