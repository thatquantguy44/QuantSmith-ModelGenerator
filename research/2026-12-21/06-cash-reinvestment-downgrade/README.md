# 06 — Cash-Collateral Reinvestment Downgrade Liquidation Policy

**A — Securities finance | US agency securities lending | Priority 92/100 | Proposal only**

## Problem and value
A downgrade in a reinvestment asset may force a sale or shorten allowed holding horizon; immediate liquidation can impose unnecessary execution losses where rules allow discretion. Decision value: $575m hypothetical affected annual turnover × 2 bp net execution improvement (hypothetical).

## Hypothesis and mathematics
Within approved policy windows reduce stressed liquidation cost by 10% without any mandate or liquidity violation relative to immediate sale.

Choose sales x_it in units; min E[sum_t,i (s_it x_it + eta_i x_it^2)+lambda shortfall_t] with cumulative sales meeting verified disposition deadline D_i, x<=held, cash>=redemption floor, and no purchases of ineligible assets. s is spread cost USD/unit; eta impact USD/unit^2.

## Data and decision time
Domain fields: holding_id, rating event, policy version, position, executable quotes, liquidity needs, approved deadline. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Rating action and rule version must be known at decision; executable bid/offer at sale, not future realized price.

- [Public foundation](https://www.sec.gov/data-research/sec-markets-data/dera-form-n-mfp-data-sets) — Monthly bulk as-filed holdings; late filings can appear in next posting.
- [Public foundation](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Public submission and XBRL APIs; custom disclosures need evidence extraction.
Licensed: Rating history, market depth, instrument terms. Permissioned: Approved cash reinvestment portfolio, mandate and redemption needs.

## Methods and evaluation
Primary gate (preregister): Within approved policy windows reduce stressed liquidation cost by 10% without any mandate or liquidity violation relative to immediate sale. Metrics: Net liquidation cost, mandate violations, stressed cash shortfall. Compare Immediate sale on confirmed downgrade vs Deadline-constrained liquidation schedule vs Stochastic impact and liquidity optimization with identical eligible universe, timestamp and execution constraints; include no-action control when applicable. Use walk-forward folds, embargo overlapping targets, untouched final holdout and time/entity block bootstrap; report confidence intervals and multiplicity-adjusted evidence across tested variants. Reject if primary threshold not met, material hard constraint breach, or performance vanishes under realistic costs. Negative fixtures: Mandatory immediate sale, gap risk, no bids, unavailable exemption. Shadow mode 30 decision days (or >=2 full release cycles for quarterly/seasonal data plus enough historical independent events), no execution, human adjudication; insufficient sample = BLOCKED.

## Economics and feasibility
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $160k; launch month 7; annual net operating benefit $115k, assumption $575m hypothetical affected annual turnover × 2 bp net execution improvement. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = +1.8%; 50% realization -49.1%; zero benefit −100%; break-even annual benefit $112.9k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.
Difficulty/feasibility: High / medium pending rights. Publication contribution: Forced-sale timing under hard mandate constraints; academic novelty unproven. Archive distinction: Cash reinvestment runoff modeled redemptions; this is downgrade-triggered asset disposition conditional on rules.

## Architecture and status
Propose Python adapter, feature builder, baseline/candidate, evaluator and audit manifest using cvxpy, scipy, polars; shared PIT/source/economics modules. BLOCKED for empirical validation: Rating history, market depth, instrument terms; Approved cash reinvestment portfolio, mandate and redemption needs. No entitlement, data licence, code, dependency lock, model fit, test, shadow run or production deployment verified. Synthetic fixtures may be constructed separately; no financial inference from them.

[Specification](SPEC.md) · [Evaluation](EVALS.md) · [Handoff](HANDOFF.md) · [Sources](SOURCES.md)
