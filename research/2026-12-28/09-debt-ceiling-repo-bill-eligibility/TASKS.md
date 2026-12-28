# Debt-ceiling bill maturity collateral substitution premium

Q27-09 | A — Securities Finance | US Treasury bill repo / money markets

- [ ] T1 / REQ-Q27-09-02 — BLOCKED: obtain and document coverage/rights for Issue-level repo rates, timestamped eligible collateral lists; verify Auction metadata and aggregate repo rates; Fed 2017 paper studies cash bill yields, not proposed repo acceptance effect. and clock At quote or daily risk review using then-published X-date projections only; OFR after published lag. DoD: source manifest and sample field lineage independently reviewed.
- [ ] T2 / AC-Q27-09-02 — BLOCKED: implement as-of adapter; test Revised X-date forecasts, small number of episodes, endogenous policy timing. DoD: future rows rejected and historical population preserved.
- [ ] T3 / REQ-Q27-09-01 — BLOCKED: implement GC rate and residual maturity and synthetic golden outcomes for y_it=alpha_i+gamma_t+beta*p_it+theta X_it+e_it; p_it scenario probability maturity falls in contemporaneously published X-date window; y issue repo spread versus matched bills or acceptance indicator. p in [0,1], predefine windows, no actual X-date hindsight. DoD: independently replicated baseline.
- [ ] T4 / REQ-Q27-09-03 — BLOCKED: implement Matched bill panel with date fixed effects and negative fixture: A bill maturity inside later revised window but outside then-known window must not be relabeled. DoD: fail-closed test and typed output.
- [ ] T5 / AC-Q27-09-01 — BLOCKED: run untouched comparison; 10% lower issue-spread MAE in held-out debt-limit episode; otherwise inconclusive, no causal claim without pretrend/placebo support. DoD: signed metrics report with intervals, capacity and costs.
- [ ] T6 / NFR-Q27-09-01 — BLOCKED: benchmark and shadow; High; historical issue quotes and power unresolved. DoD: reviewed logs, rollback and explicit human approval.
No executable task has been completed; these are design tasks.
