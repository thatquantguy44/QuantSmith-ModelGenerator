# Money-fund repo maturity-headroom pricing

Q27-01 | A — Securities Finance | US government money funds / Treasury repo

## Hypothesis
5% lower modeled opportunity cost at equal liquidity; zero rule/mandate violations in replay and stress.

## Formulation
max sum_j x_j r_j d_j/365 - costs; sum x_j = cash; sum x_j m_j + existing WAM numerator <= WAM_limit*A; impose analogous WAL and daily/weekly liquidity inequalities. x_j cash, r_j annual yield, d_j actual accrual days, m_j rule-specific maturity days, A total assets. Existing holdings and liquidity classifications are fixed at decision; no legal limit inferred.

REQ-Q27-01-01: implement Linear program with dual prices for separate WAM/WAL and liquidity limits against Highest eligible net yield with static buffer.
REQ-Q27-01-02: enforce At each quote decision; holdings effective and ingested by cutoff; N-MFP only after public dissemination, not month-end.
REQ-Q27-01-03: reproduce A demand repo notice period differs from economic expected holding period; invalid classification must block allocation.
NFR-Q27-01-01: deterministic reruns with fixed seed, immutable manifests, no sensitive public output; target p95 < 2 seconds for a single decision on synthetic local fixtures, batch fit tracked separately; benchmark before claiming.
AC-Q27-01-01: 5% lower modeled opportunity cost at equal liquidity; zero rule/mandate violations in replay and stress.
AC-Q27-01-02: no future-available input, no rights violation, no hard constraint violation; reject unsupported units and missing permissions.

Data: N-MFP monthly snapshots and rule text; no contemporaneous fund orders or executable quotes. Licensed: Tenor-specific executable repo quotes and asset liquidity classes. Permissioned: Authorized cash forecast, fund mandate, holdings and approved classification.
Risks: Future redemptions, stale fund assets and mixing legal maturities with accrual days.
Store observed_at, published_at, ingested_at, available_at=max(published_at, ingested_at), source_id, version, entity_id, units, rights and content hash. Require available_at <= decision_at; keep raw vintages immutable; unknown timestamps/units/rights block features. Fit transformations only on training. Preserve delisted, rejected, failed and withdrawn observations where legally permitted. No restricted or internal records in this public repository.
All values USD thousands, assumptions only: 24-month build/data/maintenance cost 120; annual benefit 120 net of incremental execution frictions, launch delay 5 months; driver $600m average eligible cash x 2 bp annual net improvement. Undiscounted ROI = (B*(24-d)/12-C)/C = +58.3%; at 50% benefit -20.8%; zero benefit -100%; break-even annual benefit 75.8k. Capacity and value are not demonstrated; estimate spreads, fees, market impact, opportunity cost and adoption before approval.
