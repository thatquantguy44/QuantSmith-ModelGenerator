# SPEC — Legal-Parent Concentration Limits under Ownership Uncertainty
QMG-20261204-07 | A — Securities finance | Global repo and securities lending | Draft v0.1

## Problem and decision
Exposure aggregation by immediate entity can miss parent concentrations; missing GLEIF links do not imply independence. Escalate collateral or counterparty exposure limits robustly across legally plausible group mappings.

## Falsifiable H1
Bound-based parent aggregation detects all seeded hidden group breaches while lowering false escalations 20% against worst-case grouping.
H0: no incremental out-of-sample decision value versus feasible baseline.

## Mathematics
```text
E_g(M)=sum_i M_gi*E_i; M_gi in {0,1} legal-reviewed possible membership, E_i nonnegative exposure; max_M E_g <= limit_g for auto-pass; if lower <= limit < upper, escalate.
``

## Data and clock
Grain: LEI × effective relationship vintage × exposure date. Required: LEI relationship and exception codes, effective/record times, approved limit groups, exposures, legal overrides. Before allocation; use GLEIF snapshot available then and approved effective legal grouping; never infer guarantee from accounting consolidation. Persist observed_at, published_at, available_at, ingest_at, immutable vintage, source, license, units and timezone; available_at <= decision_at. Missing timestamps block affected evaluation.

## Baseline / model / advanced
- Baseline: Immediate LEI limit check plus manual review.
- Candidate: Interval graph grouping and robust limit test.
- Advanced: Mixed-integer assignment bounds with uncertainty provenance.
- Evaluation: Seeded breach recall, false escalations, unknown coverage, solver latency.
- Go/no-go: 100% seeded breach recall; 20% fewer false escalations versus all-unknown-worst-case; zero unapproved automatic passes.
- Main risk: Accounting ownership not legal risk group; orphan/suppressed records; stale links.
- Negative tests: Parent change, missing LEI, multiple plausible parents, invalid guarantee inference.

## Capacity, economics and publication
Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $110k; annual operating benefit after direct incremental execution costs $60k; launch delay 5 months; benefit accrued uniformly for 19 months = $95.0k. Net project ROI=(benefit−cost)/cost=-13.6%; half-benefit sensitivity -56.8%; zero benefit −100%. Lever: manual review efficiency. 2,000 escalations/year × 0.5h × $100/hour = $100k maximum labor pool; assume 60% realized = $60k/year. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.
Difficulty: Medium. Production feasibility: High synthetic; legal review mandatory. Publication potential: Partial identification and entity-risk aggregation; novelty against papers unproven. Archive comparison: Prior cross-book identity reconciler matched transaction identities; this is uncertainty-aware legal group limit aggregation, not matching trades or haircut clusters.

## Source ladder
- [GLEIF concatenated files](https://www.gleif.org/en/lei-data/gleif-concatenated-file/download-the-concatenated-file) — Level 1, Level 2 and reporting-exception files; accounting parent links are not proof of legal guarantees or netting rights. (page checked 2026-12-04).
- [DTCC rules and procedures](https://www.dtcc.com/legal/rules-and-procedures) — Public reference for custody, settlement and clearing rule documents; not an authorization or participant-level event feed. (page checked 2026-12-04).
Licensed: Licensed corporate hierarchy/identifier mapping. Permissioned: Authorized legal group definitions, exposures and limits. No raw data downloaded or redistribution rights established; official reference links do not imply sufficient granular data.

## Requirements / acceptance
- REQ-01: schema at LEI × effective relationship vintage × exposure date; AC-01: reject unavailable/revised-forward observations and unit mismatches.
- REQ-02: implement Immediate LEI limit check plus manual review; AC-02: reconcile synthetic baseline and decision costs, with matched feasible opportunities.
- REQ-03: implement Interval graph grouping and robust limit test; AC-03: reproduce frozen holdout and meet gate: 100% seeded breach recall; 20% fewer false escalations versus all-unknown-worst-case; zero unapproved automatic passes.
- REQ-04: emit Seeded breach recall, false escalations, unknown coverage, solver latency; AC-04: quantify uncertainty, capacity and negative scenarios, not only means.
- NFR-01: deterministic replay with config/data hashes; AC-05: repeat identical synthetic run, check Parent change, missing LEI, multiple plausible parents, invalid guarantee inference.
- NFR-02: fail closed on unauthorized rights/data and action; AC-06: no restricted data in artifacts and no unapproved actions.

Non-goals: live orders, legal certification, empirical claims from public proxies, or automated production approval.
