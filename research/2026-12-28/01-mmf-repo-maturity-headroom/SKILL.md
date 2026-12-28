---
name: mmf-repo-maturity-headroom
description: Evaluate money-fund repo maturity-headroom pricing with point-in-time inputs and explicit falsification.
---

# Money-fund repo maturity-headroom pricing

Q27-01 | A — Securities Finance | US government money funds / Treasury repo

1. Resolve decision and units: max sum_j x_j r_j d_j/365 - costs; sum x_j = cash; sum x_j m_j + existing WAM numerator <= WAM_limit*A; impose analogous WAL and daily/weekly liquidity inequalities. x_j cash, r_j annual yield, d_j actual accrual days, m_j rule-specific maturity days, A total assets. Existing holdings and liquidity classifications are fixed at decision; no legal limit inferred.
2. Load public references; document N-MFP monthly snapshots and rule text; no contemporaneous fund orders or executable quotes. and never substitute aggregates for missing granular labels.
3. Freeze cutoff: At each quote decision; holdings effective and ingested by cutoff; N-MFP only after public dissemination, not month-end.
4. Build Highest eligible net yield with static buffer, then Linear program with dual prices for separate WAM/WAL and liquidity limits; optional Scenario optimization under redemption and future rate uncertainty.
5. Replay A demand repo notice period differs from economic expected holding period; invalid classification must block allocation. and check Future redemptions, stale fund assets and mixing legal maturities with accrual days.
6. Apply gate 5% lower modeled opportunity cost at equal liquidity; zero rule/mandate violations in replay and stress. Return evidence manifest, metrics, costs, failed tests and abstentions. Do not declare deployment or benefits. BLOCKED: implementation and rights.
