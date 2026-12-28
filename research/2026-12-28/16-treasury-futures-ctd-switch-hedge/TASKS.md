# Treasury futures cheapest-to-deliver switch-aware DV01 hedge

Q27-16 | B — Domestic & Global Markets | US rates futures and bond portfolios

- [ ] T1 / REQ-Q27-16-02 — BLOCKED: obtain and document coverage/rights for Executable bond/futures quotes, carry/financing curve and margin assumptions; verify CME publishes conversion factors, Treasury security metadata; synchronized cash/futures execution quotes required. and clock At rebalance using then-published delivery basket and quotes; no ex-post delivered security. DoD: source manifest and sample field lineage independently reviewed.
- [ ] T2 / AC-Q27-16-02 — BLOCKED: implement as-of adapter; test Lookahead from realized delivery, stale cash marks, inconsistent notional units. DoD: future rows rejected and historical population preserved.
- [ ] T3 / REQ-Q27-16-01 — BLOCKED: implement Current CTD DV01 hedge and synthetic golden outcomes for min_x sum_s p_s (DV01_port,s - x*DV01_ctd(s)/CF_ctd(s))^2 + lambda*c*abs(x-x0); x integer futures contracts with consistent par scaling; c cost, CF conversion factor, p scenario weights; CTD chosen by minimum delivery cost including carry; margin and position caps. DoD: independently replicated baseline.
- [ ] T4 / REQ-Q27-16-03 — BLOCKED: implement Scenario CTD selection and integer hedge sizing and negative fixture: Scenario shifts CTD to different duration; single-bond assumption must fail fixture. DoD: fail-closed test and typed output.
- [ ] T5 / AC-Q27-16-01 — BLOCKED: run untouched comparison; 10% lower hedge P&L RMSE at comparable cost and margin; zero position cap breaches. DoD: signed metrics report with intervals, capacity and costs.
- [ ] T6 / NFR-Q27-16-01 — BLOCKED: benchmark and shadow; High; conditional on quotes and execution. DoD: reviewed logs, rollback and explicit human approval.
No executable task has been completed; these are design tasks.
