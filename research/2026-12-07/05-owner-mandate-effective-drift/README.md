# Beneficial-Owner Lending Mandate Effective-Date Drift
**A05 · Securities finance · Global agent securities lending · 93/100 · design only**
## Research question
Signed mandate amendments may change whether already-open or new loans remain permitted, and operations may apply the wrong version. Decision hypothesis: Event-sourced authorization replay catches all seeded grandfathering/expiry violations and reduces manual false flags by 25%.
## Mathematical specification
A(l,t)=AND_k r_k(l,version(t),status_l); r_k Boolean signed mandate rule, A authorization; unknown→review, not permit. Existing loans distinguish grandfathered vs immediate prohibition; no automatic recalls.
## Design
Data: mandate version, signed/received/effective timestamps, rule scope, grandfather flag, loan origination and status. Availability: Evaluate at origination and every effective rule transition using only received signed versions; future effective amendments are not retroactive.
Baseline: Latest mandate snapshot applied to all loans. Candidate: Bitemporal rules and transition replay. Advanced: SMT counterexample generation and differential policy testing.
Metrics: seeded violation recall, false flags, rule provenance completeness. Go/no-go: 100% seeded unauthorized cases detected; ≥25% fewer false flags; every decision cites rule version.
Risk: Text is not legal approval; missing grandfather clause means escalation.. Capacity: Pilot synthetic mandates and read-only reports; reviewer throughput capped; counsel confirms mappings.
Difficulty: Medium. Production feasibility: High synthetic; medium actual approval. Publication potential: Temporal compliance verification.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $100k (development, data and maintenance); launch after 4 months; annual operating benefit net of direct incremental execution costs $105k, assumed from 500 review hours × $150 plus $30k annual rework reduction. Gross 24-month benefit $175.0k; net ROI +75.0% = (benefit−cost)/cost. At 50% benefit realization ROI -12.5%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $60.0k.
## Sources and novelty
- [SEC N-PORT datasets](https://www.sec.gov/data-research/sec-markets-data/form-n-port-data-sets) — Publicly disseminated fund holdings; bulk releases quarterly, cannot establish individual loan-return clocks or owner-specific permissions. (page checked 2026-12-07; actual dataset coverage and rights not verified).
- [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Submissions and XBRL APIs; use actual accession/publication and original document rather than revised facts. (page checked 2026-12-07; actual dataset coverage and rights not verified).
Licensed: Licensed issuer classifications if required. Permissioned: Authorized signed owner mandates and loan events (not in public repository).
Batch 14 eligibility clause compiler creates collateral constraints; this validates temporal lending authorization across existing/new loans.
## Status
No data downloaded, implementation, empirical tests or realized economics. See [SPEC](SPEC.md), [EVALS](EVALS.md), [SOURCES](SOURCES.md), [AGENT](AGENT.md), [SKILL](SKILL.md), [PROMPT](PROMPT.md), [TOOLING](TOOLING.md), [WORKFLOW](WORKFLOW.md), [RUNTIME](RUNTIME.md), [PLAN](PLAN.md), [TASKS](TASKS.md), [ROADMAP](ROADMAP.md), [HANDOFF](HANDOFF.md).
