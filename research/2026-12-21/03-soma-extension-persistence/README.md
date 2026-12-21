# 03 — SOMA Loan Extension Persistence and Scarcity Duration

**A — Securities finance | US Treasury securities lending | Priority 95/100 | Proposal only**

## Problem and value
Auction demand alone misses persistence when an existing loan is extended rather than returned. Decision value: $450m hypothetical monitored financing × 2 bp net annual decision value (hypothetical).

## Hypothesis and mathematics
Extension-aware features reduce next-five-business-day issue scarcity forecast pinball loss by 10% over auction-only signals.

Let E_it be observed extension amount, A_it ordinary auction accepted amount and q_it=E_it/(E_it+A_it+epsilon). Quantile regression Q_tau(y_i,t+5)=alpha_i+beta q_it+gamma log(1+A_it)+theta X_it; y is issue-level GC minus special repo rate, bp. No inference of individual borrower identity.

## Data and decision time
Domain fields: CUSIP, operation_type, accepted_par, extension_par, extension_fee, released_at, GC/specific repo rate. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Only after operation results disseminate; exclude exercises and use licensed quotes timestamped before prediction; later labels withheld.

- [Public foundation](https://www.newyorkfed.org/markets/desk-operations/securities-lending) — Operations results include auctions, small-value exercises and extensions; not proof of dealer-level inventory.
- [Public foundation](https://markets.newyorkfed.org/static/docs/markets-api.html) — API documents securities lending and extensions separately.
- [Public foundation](https://www.financialresearch.gov/short-term-funding-monitor/datasets/repo/) — Preliminary 3pm ET; cleared usually one-day lag, triparty two; confidentiality suppression.
Licensed: CUSIP specific repo quotes. Permissioned: Approved desk scarcity alerts and economic capacity.

## Methods and evaluation
Primary gate (preregister): Extension-aware features reduce next-five-business-day issue scarcity forecast pinball loss by 10% over auction-only signals. Metrics: Pinball loss at 0.9, calibration, stable issue holdout. Compare Lagged specialness and ordinary auction demand vs Panel quantile regression with extension share vs Hierarchical duration-state model with interval-censored episodes with identical eligible universe, timestamp and execution constraints; include no-action control when applicable. Use walk-forward folds, embargo overlapping targets, untouched final holdout and time/entity block bootstrap; report confidence intervals and multiplicity-adjusted evidence across tested variants. Reject if primary threshold not met, material hard constraint breach, or performance vanishes under realistic costs. Negative fixtures: Exercise mixed into extensions, zero amounts, missing quotes not zero. Shadow mode 30 decision days (or >=2 full release cycles for quarterly/seasonal data plus enough historical independent events), no execution, human adjudication; insufficient sample = BLOCKED.

## Economics and feasibility
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $105k; launch month 5; annual net operating benefit $90k, assumption $450m hypothetical monitored financing × 2 bp net annual decision value. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = +35.7%; 50% realization -32.1%; zero benefit −100%; break-even annual benefit $66.3k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.
Difficulty/feasibility: Medium / high public monitoring, conditional economics. Publication contribution: Public extension-specific scarcity persistence; academic novelty unproven. Archive distinction: Prior SOMA exercise filtering is input hygiene; this estimates extension persistence after filtering.

## Architecture and status
Propose Python adapter, feature builder, baseline/candidate, evaluator and audit manifest using polars, statsmodels, scipy; shared PIT/source/economics modules. BLOCKED for empirical validation: CUSIP specific repo quotes; Approved desk scarcity alerts and economic capacity. No entitlement, data licence, code, dependency lock, model fit, test, shadow run or production deployment verified. Synthetic fixtures may be constructed separately; no financial inference from them.

[Specification](SPEC.md) · [Evaluation](EVALS.md) · [Handoff](HANDOFF.md) · [Sources](SOURCES.md)
