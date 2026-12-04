# SPEC — Segment Geography Disclosure Change Detector for Equity Risk
QMG-20261204-19 | B — Domestic/global quant | US and foreign SEC-reporting multinational equities | Draft v0.1

## Problem and decision
Reported regional revenue can change due to reclassification rather than real economic exposure, corrupting factor backtests. Abstain from geographic risk updates when segment definitions change without a reconcilable bridge.

## Falsifiable H1
Evidence-aware geographic exposure reconstruction achieves >=98% extraction precision and reduces false factor exposure changes by 30% vs latest-tag joins.
H0: no incremental out-of-sample decision value versus feasible baseline.

## Mathematics
```text
R_{i,r,t}=sum_j a_{rj,t}rev_{ij,t}; a mapping weight in [0,1], sum_r a=1 for disclosed region segments; unresolved mapping -> interval or abstain; require sum_r R reconciles total disclosed geography within rounding tolerance.
``

## Data and clock
Grain: issuer × filing accession × segment label × fiscal period. Required: 10-K/20-F geography table, taxonomy contexts, amendments, reported totals, prior segment labels and definition passages. First public filing dissemination; prior as-of mapping frozen; later recast values only as new information. Persist observed_at, published_at, available_at, ingest_at, immutable vintage, source, license, units and timezone; available_at <= decision_at. Missing timestamps block affected evaluation.

## Baseline / model / advanced
- Baseline: Latest standardized geography tags with name matching.
- Candidate: Evidence-span extraction and constrained revenue bridge with abstention.
- Advanced: Human-labeled semantic matching with uncertainty calibration and change-point detection.
- Evaluation: Precision, reconciliation error, false exposure changes, coverage.
- Go/no-go: 98% precision; >=30% false-change reduction on blinded labeled filings; >=70% coverage; zero silently unbalanced tables.
- Main risk: Segment labels ambiguous, overlapping geography and customer location, reporting currency, issuer selection.
- Negative tests: Recast prior year, mixed dimension, missing total, overlapping region, prompt injection in filing.

## Capacity, economics and publication
Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $105k; annual operating benefit after direct incremental execution costs $100k; launch delay 4 months; benefit accrued uniformly for 20 months = $166.7k. Net project ROI=(benefit−cost)/cost=+58.7%; half-benefit sensitivity -20.6%; zero benefit −100%. Lever: analyst extraction and reconciliation time. 4,000 filings/year × 0.25h × $100/hour = $100k/year assumed time savings; don't count overlapping XBRL pipeline benefits. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.
Difficulty: Medium. Production feasibility: Very high for public filing prototype. Publication potential: Financial NLP, semantic data lineage and risk factor measurement; novelty against papers unproven. Archive comparison: Prior XBRL cash-conversion lineage handled financial-statement restatements; this specifically resolves geographic segment semantic mapping with mass-balance and abstention.

## Source ladder
- [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Public submissions and extracted XBRL; filing acceptance/dissemination must be joined to report dates. (page checked 2026-12-04).
- [GLEIF concatenated files](https://www.gleif.org/en/lei-data/gleif-concatenated-file/download-the-concatenated-file) — Level 1, Level 2 and reporting-exception files; accounting parent links are not proof of legal guarantees or netting rights. (page checked 2026-12-04).
Licensed: Licensed standardized geographic revenue and market factor data. Permissioned: Approved analyst labels and exposure use cases; no proprietary data in public output. No raw data downloaded or redistribution rights established; official reference links do not imply sufficient granular data.

## Requirements / acceptance
- REQ-01: schema at issuer × filing accession × segment label × fiscal period; AC-01: reject unavailable/revised-forward observations and unit mismatches.
- REQ-02: implement Latest standardized geography tags with name matching; AC-02: reconcile synthetic baseline and decision costs, with matched feasible opportunities.
- REQ-03: implement Evidence-span extraction and constrained revenue bridge with abstention; AC-03: reproduce frozen holdout and meet gate: 98% precision; >=30% false-change reduction on blinded labeled filings; >=70% coverage; zero silently unbalanced tables.
- REQ-04: emit Precision, reconciliation error, false exposure changes, coverage; AC-04: quantify uncertainty, capacity and negative scenarios, not only means.
- NFR-01: deterministic replay with config/data hashes; AC-05: repeat identical synthetic run, check Recast prior year, mixed dimension, missing total, overlapping region, prompt injection in filing.
- NFR-02: fail closed on unauthorized rights/data and action; AC-06: no restricted data in artifacts and no unapproved actions.

Non-goals: live orders, legal certification, empirical claims from public proxies, or automated production approval.
