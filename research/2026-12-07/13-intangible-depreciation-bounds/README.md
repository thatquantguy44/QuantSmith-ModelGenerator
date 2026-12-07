# US Intangible Capital Depreciation Identification Bounds
**B13 · Domestic/global quantitative markets · US equities · 95/100 · design only**
## Research question
Intangible-adjusted value rankings depend heavily on unobservable useful lives; point estimates can create false precision. Decision hypothesis: A range of plausible industry-specific depreciation rates yields more stable net-of-cost value rankings and improves holdout ROIC forecast MAE by 5% versus fixed depreciation.
## Mathematical specification
K_i,t(δ)=(1−δ_s)K_i,t−1+R&D_i,t, δ_s∈[δlow_s,δhigh_s]; adjusted book B*=B+K minus already capitalized amount; rank intervals across δ; abstain if sign flips; no double count.
## Design
Data: as-filed R&D, capitalized software/intangibles, book equity, industry, delistings, return/ROIC outcomes. Availability: At EDGAR accession availability; annual/quarterly units align; estimates trained only past data; preserve missing R&D as missing.
Baseline: Standard book-to-market and fixed-depreciation intangible factor. Candidate: Partial-identification rank intervals and abstention. Advanced: Hierarchical depreciation estimation with robust portfolio constraints.
Metrics: ROIC MAE, rank stability, coverage, net turnover-adjusted return. Go/no-go: ≥5% ROIC MAE improvement vs fixed model, rank coverage ≥60%; net return reported not assumed.
Risk: Existing intangible factors are established; proposed novelty is uncertainty bounds, not capitalization itself.. Capacity: Quarterly analysis; limit trade to liquid universe and turnover budget; licensed delisting history required.
Difficulty: Medium. Production feasibility: High prototype; medium empirical. Publication potential: Partial identification of intangible value factor, compare cited papers.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $125k (development, data and maintenance); launch after 5 months; annual operating benefit net of direct incremental execution costs $100k, assumed from 500 analyst hours × $150 plus $25k annual model-validation savings. Gross 24-month benefit $158.3k; net ROI +26.7% = (benefit−cost)/cost. At 50% benefit realization ROI -36.7%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $78.9k.
## Sources and novelty
- [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Submissions and XBRL APIs; use actual accession/publication and original document rather than revised facts. (page checked 2026-12-07; actual dataset coverage and rights not verified).
- [SEC financial statement and notes data](https://www.sec.gov/data-research/sec-markets-data/financial-statement-notes-data-sets) — As-filed numeric and text disclosures in monthly bulk files; availability of individual note fields varies. (page checked 2026-12-07; actual dataset coverage and rights not verified).
- [Eisfeldt, Kim and Papanikolaou, Intangible Value (2020, revised 2021)](https://www.nber.org/papers/w28056) — Existing intangible-adjusted value factor is benchmark, not novelty claim. (page checked 2026-12-07; actual dataset coverage and rights not verified).
- [Eisfeldt et al., Intangible Intensity (2026)](https://www.nber.org/papers/w34882) — Text-based intangible theme scoring; use as literature comparator rather than claiming new text methodology. (page checked 2026-12-07; actual dataset coverage and rights not verified).
Licensed: Licensed survivorship-free fundamentals and total returns. Permissioned: Approved factor risk and execution-cost data (not in public repository).
Batch 18 XBRL cash-conversion lineage targets accrual reversals; here valuation sensitivity to unidentified depreciation.
## Status
No data downloaded, implementation, empirical tests or realized economics. See [SPEC](SPEC.md), [EVALS](EVALS.md), [SOURCES](SOURCES.md), [AGENT](AGENT.md), [SKILL](SKILL.md), [PROMPT](PROMPT.md), [TOOLING](TOOLING.md), [WORKFLOW](WORKFLOW.md), [RUNTIME](RUNTIME.md), [PLAN](PLAN.md), [TASKS](TASKS.md), [ROADMAP](ROADMAP.md), [HANDOFF](HANDOFF.md).
