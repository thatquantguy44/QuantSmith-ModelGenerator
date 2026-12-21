# 12 — Australian Building Approval-to-Commencement Conversion and Supplier Demand

**B — Domestic/global quant | Australian equities and macro | Priority 96/100 | Proposal only**

## Problem and value
Building approvals need not translate into starts or materials revenue; cancellation and delay vary by building type. Decision value: $500m hypothetical sector exposure × 2 bp annual net decision benefit (hypothetical).

## Hypothesis and mathematics
Cohort conversion model reduces next-two-quarter starts RMSE by 10% versus lagged approvals regression.

Let A_rt approvals cohort; S_rt=sum_{k=0}^K A_r,t-k p_rk + u_rt, p>=0, sum_k p<=1, u captures unmatched series/revisions not assumed cancellations. Exposure F_i=sum_r w_ir S_rt with predetermined weights.

## Data and decision time
Domain fields: region, building_type, approval_count, commencements, completion_count, release_version, issuer geography. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Monthly approvals and quarterly building activity only at first release; Sep-quarter activity scheduled Jan 13 2027 excluded.

- [Public foundation](https://www.abs.gov.au/statistics/industry/building-and-construction/building-approvals-australia) — Historical approval releases; future release dates and revisions must be captured.
- [Public foundation](https://www.abs.gov.au/statistics/industry/building-and-construction/building-activity-australia) — Quarterly activity; September 2026 release scheduled Jan 13 2027; no future results used.
- [Public foundation](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Public submission and XBRL APIs; custom disclosures need evidence extraction.
Licensed: Issuer segments, market returns and construction materials exposure. Permissioned: Approved sector coverage and decision usage.

## Methods and evaluation
Primary gate (preregister): Cohort conversion model reduces next-two-quarter starts RMSE by 10% versus lagged approvals regression. Metrics: RMSE, MAE, cohort mass conservation. Compare Lagged approvals and prior starts vs Constrained distributed-lag cohort model vs Hierarchical state space with cohort attrition and vintage error with identical eligible universe, timestamp and execution constraints; include no-action control when applicable. Use walk-forward folds, embargo overlapping targets, untouched final holdout and time/entity block bootstrap; report confidence intervals and multiplicity-adjusted evidence across tested variants. Reject if primary threshold not met, material hard constraint breach, or performance vanishes under realistic costs. Negative fixtures: Revised approvals, inconsistent units, incomplete quarter, seasonal change. Shadow mode 30 decision days (or >=2 full release cycles for quarterly/seasonal data plus enough historical independent events), no execution, human adjudication; insufficient sample = BLOCKED.

## Economics and feasibility
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $110k; launch month 5; annual net operating benefit $100k, assumption $500m hypothetical sector exposure × 2 bp annual net decision benefit. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = +43.9%; 50% realization -28.0%; zero benefit −100%; break-even annual benefit $69.5k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.
Difficulty/feasibility: Medium / high public prototype. Publication contribution: Cohort conversion of permits into real activity; academic novelty unproven. Archive distinction: German backlog conversion is manufacturing orders; this is residential approval cohort/commencement with physical units.

## Architecture and status
Propose Python adapter, feature builder, baseline/candidate, evaluator and audit manifest using scipy, statsmodels, polars; shared PIT/source/economics modules. BLOCKED for empirical validation: Issuer segments, market returns and construction materials exposure; Approved sector coverage and decision usage. No entitlement, data licence, code, dependency lock, model fit, test, shadow run or production deployment verified. Synthetic fixtures may be constructed separately; no financial inference from them.

[Specification](SPEC.md) · [Evaluation](EVALS.md) · [Handoff](HANDOFF.md) · [Sources](SOURCES.md)
