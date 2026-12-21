# 14 — US Duty Drawback Lag and Net Tariff Exposure

**B — Domestic/global quant | US import/export industrial equities | Priority 94/100 | Proposal only**

## Problem and value
Gross duties may overstate net tariff burden when eligible refunds are received with a lag; aggregate trade data cannot establish company claims. Decision value: $500m hypothetical industrial coverage × 2 bp annual net decision benefit (hypothetical).

## Hypothesis and mathematics
Evidence-backed refund bounds improve next-quarter cash-flow margin MAE by 10% over gross tariff proxy, with 98% extraction precision.

Net cash burden C_t=D_t-R_t, R_t=sum_k q_k d_k e_k a_k where d eligible duty per unit, e verified eligible fraction, a observed paid indicator; unknown e/a produce [0, eligible upper bound]. Forecast refund lag separately; never infer entitlement from exports alone.

## Data and decision time
Domain fields: HTS code, tariff rate, import/export aggregates, issuer disclosure, eligible program, refund filing/payment evidence. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Use tariff rules effective and published by decision, original trade releases and filing acceptance; later refunds labels.

- [Public foundation](https://dataweb.usitc.gov/) — Public aggregate trade and tariff data; June revisions and no firm-level transactions.
- [Public foundation](https://cbpcomplaints.cbp.gov/s/article/Article-1152?language=en_US) — Drawback claims require electronic filing; claim eligibility and actual refunds not established by import/export aggregates.
- [Public foundation](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Public submission and XBRL APIs; custom disclosures need evidence extraction.
Licensed: Licensed product-to-company mapping and company financials. Permissioned: Approved issuer research exposure and net cash-flow labels.

## Methods and evaluation
Primary gate (preregister): Evidence-backed refund bounds improve next-quarter cash-flow margin MAE by 10% over gross tariff proxy, with 98% extraction precision. Metrics: Margin MAE, bound coverage, extraction precision. Compare Gross import duty proxy vs Partial-identification net cash burden model vs Hierarchical refund timing model with evidence spans with identical eligible universe, timestamp and execution constraints; include no-action control when applicable. Use walk-forward folds, embargo overlapping targets, untouched final holdout and time/entity block bootstrap; report confidence intervals and multiplicity-adjusted evidence across tested variants. Reject if primary threshold not met, material hard constraint breach, or performance vanishes under realistic costs. Negative fixtures: Ineligible tariff, duplicate claims, retroactive tariff revisions, export not qualifying. Shadow mode 30 decision days (or >=2 full release cycles for quarterly/seasonal data plus enough historical independent events), no execution, human adjudication; insufficient sample = BLOCKED.

## Economics and feasibility
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $135k; launch month 6; annual net operating benefit $100k, assumption $500m hypothetical industrial coverage × 2 bp annual net decision benefit. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = +11.1%; 50% realization -44.4%; zero benefit −100%; break-even annual benefit $90.0k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.
Difficulty/feasibility: High / medium; firm claims usually unavailable. Publication contribution: Tariff cash-flow timing under partial identification; academic novelty unproven. Archive distinction: Trade shock work used export network exposures; this studies refund timing and gross/net duty accounting.

## Architecture and status
Propose Python adapter, feature builder, baseline/candidate, evaluator and audit manifest using polars, scipy, statsmodels; shared PIT/source/economics modules. BLOCKED for empirical validation: Licensed product-to-company mapping and company financials; Approved issuer research exposure and net cash-flow labels. No entitlement, data licence, code, dependency lock, model fit, test, shadow run or production deployment verified. Synthetic fixtures may be constructed separately; no financial inference from them.

[Specification](SPEC.md) · [Evaluation](EVALS.md) · [Handoff](HANDOFF.md) · [Sources](SOURCES.md)
