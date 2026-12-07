# SOURCES — A03 — Borrower-Initiated Return Batch Timing and Relending
## 1. Public/free starting points
- [SEC N-PORT datasets](https://www.sec.gov/data-research/sec-markets-data/form-n-port-data-sets) — Publicly disseminated fund holdings; bulk releases quarterly, cannot establish individual loan-return clocks or owner-specific permissions. (page checked 2026-12-07; actual dataset coverage and rights not verified).
- [OFR repo release](https://www.financialresearch.gov/short-term-funding-monitor/datasets/repo/) — Aggregate cleared and tri-party series are generally delayed one and two days respectively, preliminary daily update at 3 PM; not executable quotes. (page checked 2026-12-07; actual dataset coverage and rights not verified).
Required data: loan_id, return_notice_time, actual_settlement_time, security, shares, relending demand, cutoffs. Public context is not proof of complete granular data. Predict on received return notice; only settlement confirmation permits new delivery; retain censored outstanding loans.
## 2. Licensed
Licensed securities loan lifecycle and fee benchmark; verify cost, history, entitlement and redistribution before access.
## 3. Permissioned
Approved notice, settlement, demand and eligibility history; only approved private environment, never publish raw records.
## Evidence
Claim ledger includes link, release date, as-of timestamp, available_at, version, source class and limitations. Paper links where present are background/comparators, not confirmation of proposed H1. No dataset ingested. Borrower return notices not guaranteed; competing recalls and endogenous demand.
