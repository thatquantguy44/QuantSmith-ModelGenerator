# US operating-lease CPI escalator exposure

Q27-11 | B — Domestic & Global Markets | US retail and logistics equities/credit

- [ ] T1 / REQ-Q27-11-02 — BLOCKED: obtain and document coverage/rights for Issuer estimates and historical equity/credit prices; verify EDGAR filings available; clause granularity and issuer coverage uncertain, XBRL alone insufficient. and clock At first filing dissemination; next-quarter forecasts exclude later lease revisions and CPI releases. DoD: source manifest and sample field lineage independently reviewed.
- [ ] T2 / AC-Q27-11-02 — BLOCKED: implement as-of adapter; test Lease disclosure survivorship, renewal selection, double-counting variable rent. DoD: future rows rejected and historical population preserved.
- [ ] T3 / REQ-Q27-11-01 — BLOCKED: implement Lagged rent expense and headline CPI and synthetic golden outcomes for DeltaRent_s=sum_b A_b r_b [clip(beta_b*pi_s,floor_b,cap_b)]*eligible_fraction_b; A area, r base rent per area, beta CPI linkage, pi inflation, floors/caps contractual growth, fraction reset within horizon. Fixed and variable components separate; no assumed clause when absent. DoD: independently replicated baseline.
- [ ] T4 / REQ-Q27-11-03 — BLOCKED: implement Evidence-backed lease cohort cash-flow bridge and negative fixture: Fixed rent with no CPI clause must not be labeled floating; unknown cap returns interval. DoD: fail-closed test and typed output.
- [ ] T5 / AC-Q27-11-01 — BLOCKED: run untouched comparison; 10% lower next-year rent cash-flow MAE at >=60% issuer coverage; 98% clause extraction precision. DoD: signed metrics report with intervals, capacity and costs.
- [ ] T6 / NFR-Q27-11-01 — BLOCKED: benchmark and shadow; Medium; high public prototype. DoD: reviewed logs, rollback and explicit human approval.
No executable task has been completed; these are design tasks.
