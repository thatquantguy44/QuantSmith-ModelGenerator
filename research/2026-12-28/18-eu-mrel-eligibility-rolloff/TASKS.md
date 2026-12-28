# EU bank MREL eligibility roll-off and non-call spread

Q27-18 | B — Domestic & Global Markets | European bank senior nonpreferred credit

- [ ] T1 / REQ-Q27-18-02 — BLOCKED: obtain and document coverage/rights for Bond prospectuses, historical executable spreads, call notices; verify EBA Dec 2 dashboard is aggregate and reports roll-over needs; not issuer-specific permission or holdings. and clock At issuer disclosure or resolution authority publication; call announcement only once released. DoD: source manifest and sample field lineage independently reviewed.
- [ ] T2 / AC-Q27-18-02 — BLOCKED: implement as-of adapter; test Conditioning only on called bonds, assuming call date equals eligibility roll-off, lookahead on approval. DoD: future rows rejected and historical population preserved.
- [ ] T3 / REQ-Q27-18-01 — BLOCKED: implement Lagged spreads and years to call and synthetic golden outcomes for H_t=E_t-R_t; E_t=sum_i N_i I(eligible_i(t))+approved capital; R requirement in same currency/basis; for issuer decision model P(noncall_i)=logit(a+b*H_t+c*refinancing_cost+X); N nominal; eligibility and legal permission separately verified. DoD: independently replicated baseline.
- [ ] T4 / REQ-Q27-18-03 — BLOCKED: implement Eligibility timeline plus hierarchical logistic hazard and negative fixture: A bond eligible today falls below residual-maturity requirement before maturity; do not assume automatic redemption. DoD: fail-closed test and typed output.
- [ ] T5 / AC-Q27-18-01 — BLOCKED: run untouched comparison; 10% lower Brier score for non-call at scheduled date, retain all eligible called/noncalled bonds. DoD: signed metrics report with intervals, capacity and costs.
- [ ] T6 / NFR-Q27-18-01 — BLOCKED: benchmark and shadow; High; issuer data and legal approval needed. DoD: reviewed logs, rollback and explicit human approval.
No executable task has been completed; these are design tasks.
