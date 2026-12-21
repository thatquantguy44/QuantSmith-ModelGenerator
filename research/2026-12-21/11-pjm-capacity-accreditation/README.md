# 11 — PJM Capacity Accreditation and Generator Earnings Exposure

**B — Domestic/global quant | US power equities and credit | Priority 97/100 | Proposal only**

## Problem and value
Nameplate MW differs from accredited capacity and clearing revenue; auction announcements alone are not earnings. Decision value: $600m hypothetical monitored utility exposure × 2 bp net annual decision value (hypothetical).

## Hypothesis and mathematics
Accredited-capacity scenarios improve next-year contracted capacity revenue MAE by 10% over nameplate MW × zonal price.

R_i=sum_z MW_i,z^accredited × price_z(USD/MW-day) × eligible days × committed_fraction minus penalties; constrain committed MW<=accredited MW; unknown commitments produce bounds. Compare changes to reported segment revenue, not aggregate equity returns.

## Data and decision time
Domain fields: plant_id, zone, accreditation, delivery_year, auction price, commitment evidence, filing acceptance time. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Freeze public preauction inputs Dec 21; Dec 22 after 4pm ET scheduled result excluded. Only apply to future delivery year, never current revenue.

- [Public foundation](https://www.pjm.com/markets-and-operations/rpm.aspx) — Capacity auction parameters and delivery-year materials; generator-specific economics need separate evidence.
- [Public foundation](https://insidelines.pjm.com/pjm-capacity-auction-for-2029-2030-delivery-year-opens/) — December 9 announcement: 2029/30 auction closed Dec 15; results scheduled Dec 22 after 4pm ET, excluded at Dec 21 cutoff.
- [Public foundation](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Public submission and XBRL APIs; custom disclosures need evidence extraction.
Licensed: Plant-level accreditation, price histories and security returns. Permissioned: Approved exposure mapping and portfolio risk limits.

## Methods and evaluation
Primary gate (preregister): Accredited-capacity scenarios improve next-year contracted capacity revenue MAE by 10% over nameplate MW × zonal price. Metrics: Revenue MAE, interval coverage, mapping precision>=98%. Compare Nameplate MW × zonal clearing price vs Accreditation-adjusted revenue bridge vs Scenario optimization of performance penalties, hedges and resource retirements with identical eligible universe, timestamp and execution constraints; include no-action control when applicable. Use walk-forward folds, embargo overlapping targets, untouched final holdout and time/entity block bootstrap; report confidence intervals and multiplicity-adjusted evidence across tested variants. Reject if primary threshold not met, material hard constraint breach, or performance vanishes under realistic costs. Negative fixtures: Auction result leak, missing award, nameplate/accredited mix, double count contracts. Shadow mode 30 decision days (or >=2 full release cycles for quarterly/seasonal data plus enough historical independent events), no execution, human adjudication; insufficient sample = BLOCKED.

## Economics and feasibility
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $120k; launch month 4; annual net operating benefit $120k, assumption $600m hypothetical monitored utility exposure × 2 bp net annual decision value. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = +66.7%; 50% realization -16.7%; zero benefit −100%; break-even annual benefit $72.0k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.
Difficulty/feasibility: Medium-high / high public scenario, award data conditional. Publication contribution: Capacity accreditation versus energy output in market valuation; academic novelty unproven. Archive distinction: Previous power congestion and weather projects concern energy price; this prices forward capacity remuneration.

## Architecture and status
Propose Python adapter, feature builder, baseline/candidate, evaluator and audit manifest using polars, scipy, statsmodels; shared PIT/source/economics modules. BLOCKED for empirical validation: Plant-level accreditation, price histories and security returns; Approved exposure mapping and portfolio risk limits. No entitlement, data licence, code, dependency lock, model fit, test, shadow run or production deployment verified. Synthetic fixtures may be constructed separately; no financial inference from them.

[Specification](SPEC.md) · [Evaluation](EVALS.md) · [Handoff](HANDOFF.md) · [Sources](SOURCES.md)
