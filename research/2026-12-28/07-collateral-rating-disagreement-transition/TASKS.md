# Split-rating collateral eligibility transition

Q27-07 | A — Securities Finance | US/EU corporate bond collateral

- [ ] T1 / REQ-Q27-07-02 — BLOCKED: obtain and document coverage/rights for Timestamped rating announcements, bond prices, eligibility feeds; verify Public filings and aggregate repo context; no validated multi-agency historical rating series. and clock At rating notification or daily review after actual release; withdrawn ratings retain explicit unknown status. DoD: source manifest and sample field lineage independently reviewed.
- [ ] T2 / AC-Q27-07-02 — BLOCKED: implement as-of adapter; test Restated rating histories and hindsight-selected agencies; ratings not equivalent to eligibility. DoD: future rows rejected and historical population preserved.
- [ ] T3 / REQ-Q27-07-01 — BLOCKED: implement Current approved composite rating only and synthetic golden outcomes for min_x c*x+E[p*(R-V_s(x))_+]; V_s=sum_i q_i v_i h_i^adj I(approved_rule(ratings_i,s)); x replacements; q quantity, v price, h^adj haircut multiplier, R required value; eligible substitutes, issuer limits and coverage mandatory. DoD: independently replicated baseline.
- [ ] T4 / REQ-Q27-07-03 — BLOCKED: implement Ordered rating transition model with disagreement features and negative fixture: Two agencies disagree and mandate uses lower rating; engine must obey mandate not average. DoD: fail-closed test and typed output.
- [ ] T5 / AC-Q27-07-01 — BLOCKED: run untouched comparison; 10% lower stressed forced-substitution cost at comparable carry; zero seeded eligibility breaches. DoD: signed metrics report with intervals, capacity and costs.
- [ ] T6 / NFR-Q27-07-01 — BLOCKED: benchmark and shadow; High; licensing and mandate review. DoD: reviewed logs, rollback and explicit human approval.
No executable task has been completed; these are design tasks.
