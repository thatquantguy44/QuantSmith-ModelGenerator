# 15 — Korea Insurer K-ICS Transitional-Capital Dependence

**B — Domestic/global quant | Korean insurance equities and credit | Priority 93/100 | Proposal only**

## Problem and value
Reported solvency ratios after transitional relief can mask sensitivity to phase-out or capital composition changes. Decision value: $500m hypothetical insurer exposure × 2 bp annual decision value (hypothetical).

## Hypothesis and mathematics
Transition-adjusted solvency features improve four-quarter capital-action Brier score by 10% versus headline K-ICS alone.

For reported available A and required R, ratio S=A/R. Under independently documented relief effects a,r, S0=(A-a)/(R-r) where R-r>0; if only ranges known, compute bounds; classify future dividend reduction/capital issue using lagged S0 and controls.

## Data and decision time
Domain fields: insurer_id, available_capital, required_capital, relief type and amount, disclosure date, capital action. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Use Dec 10 release for Sep-end ratios only after publication; approved transition schedule frozen by vintage.

- [Public foundation](https://eiec.kdi.re.kr/policy/materialView.do?depth1=L0000&depth2=L0400&device=&num=291092&pg=&pp=&search_txt=&topic=&type=J) — Dec 10 2026 supervisory release summary covers Sep-end insurer K-ICS ratios after transitional measures.
- [Public foundation](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Public submission and XBRL APIs; custom disclosures need evidence extraction.
Licensed: Insurer financial histories and credit prices. Permissioned: Approved portfolio weights and action labels.

## Methods and evaluation
Primary gate (preregister): Transition-adjusted solvency features improve four-quarter capital-action Brier score by 10% versus headline K-ICS alone. Metrics: Brier, interval coverage, capital-action recall. Compare Headline reported solvency ratio vs Bounded transition-adjusted logistic panel vs Hierarchical stress survival with changing relief schedule with identical eligible universe, timestamp and execution constraints; include no-action control when applicable. Use walk-forward folds, embargo overlapping targets, untouched final holdout and time/entity block bootstrap; report confidence intervals and multiplicity-adjusted evidence across tested variants. Reject if primary threshold not met, material hard constraint breach, or performance vanishes under realistic costs. Negative fixtures: Mix before/after relief, denominator zero, retroactive phase-out knowledge. Shadow mode 30 decision days (or >=2 full release cycles for quarterly/seasonal data plus enough historical independent events), no execution, human adjudication; insufficient sample = BLOCKED.

## Economics and feasibility
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $140k; launch month 7; annual net operating benefit $100k, assumption $500m hypothetical insurer exposure × 2 bp annual decision value. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = +1.2%; 50% realization -49.4%; zero benefit −100%; break-even annual benefit $98.8k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.
Difficulty/feasibility: High / medium; translations/issuer data gate. Publication contribution: Capital quality and transitional relief measurement; academic novelty unproven. Archive distinction: Earlier pension liability and bank credit projects are not insurer capital relief; this targets regulatory numerator/denominator transitions.

## Architecture and status
Propose Python adapter, feature builder, baseline/candidate, evaluator and audit manifest using pandas, scipy, statsmodels; shared PIT/source/economics modules. BLOCKED for empirical validation: Insurer financial histories and credit prices; Approved portfolio weights and action labels. No entitlement, data licence, code, dependency lock, model fit, test, shadow run or production deployment verified. Synthetic fixtures may be constructed separately; no financial inference from them.

[Specification](SPEC.md) · [Evaluation](EVALS.md) · [Handoff](HANDOFF.md) · [Sources](SOURCES.md)
