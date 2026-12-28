# Money-fund repo maturity-headroom pricing

Q27-01 | A — Securities Finance | US government money funds / Treasury repo

- [ ] T1 / REQ-Q27-01-02 — BLOCKED: obtain and document coverage/rights for Tenor-specific executable repo quotes and asset liquidity classes; verify N-MFP monthly snapshots and rule text; no contemporaneous fund orders or executable quotes. and clock At each quote decision; holdings effective and ingested by cutoff; N-MFP only after public dissemination, not month-end. DoD: source manifest and sample field lineage independently reviewed.
- [ ] T2 / AC-Q27-01-02 — BLOCKED: implement as-of adapter; test Future redemptions, stale fund assets and mixing legal maturities with accrual days. DoD: future rows rejected and historical population preserved.
- [ ] T3 / REQ-Q27-01-01 — BLOCKED: implement Highest eligible net yield with static buffer and synthetic golden outcomes for max sum_j x_j r_j d_j/365 - costs; sum x_j = cash; sum x_j m_j + existing WAM numerator <= WAM_limit*A; impose analogous WAL and daily/weekly liquidity inequalities. x_j cash, r_j annual yield, d_j actual accrual days, m_j rule-specific maturity days, A total assets. Existing holdings and liquidity classifications are fixed at decision; no legal limit inferred. DoD: independently replicated baseline.
- [ ] T4 / REQ-Q27-01-03 — BLOCKED: implement Linear program with dual prices for separate WAM/WAL and liquidity limits and negative fixture: A demand repo notice period differs from economic expected holding period; invalid classification must block allocation. DoD: fail-closed test and typed output.
- [ ] T5 / AC-Q27-01-01 — BLOCKED: run untouched comparison; 5% lower modeled opportunity cost at equal liquidity; zero rule/mandate violations in replay and stress. DoD: signed metrics report with intervals, capacity and costs.
- [ ] T6 / NFR-Q27-01-01 — BLOCKED: benchmark and shadow; Medium; high synthetic feasibility, conditional live. DoD: reviewed logs, rollback and explicit human approval.
No executable task has been completed; these are design tasks.
