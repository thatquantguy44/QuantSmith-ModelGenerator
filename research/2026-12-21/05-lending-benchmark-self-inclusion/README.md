# 05 — Securities-Lending Benchmark Self-Inclusion Bias

**A — Securities finance | US/EU equity lending | Priority 93/100 | Proposal only**

## Problem and value
Peer performance can be mechanically compressed if the evaluated lender contributes to its own benchmark. Decision value: 500 annual attribution investigations × $200 net saved effort (hypothetical).

## Hypothesis and mathematics
Leave-one-participant-out benchmark cuts known self-inclusion bias by 50% on independently adjudicated aggregates and improves holdout fee attribution MAE by 10%.

Given weighted mean B=sum_j w_j f_j/W, B_-k=(WB-w_k f_k)/(W-w_k) for W>w_k. Bias B-B_-k; if contributor shares unknown bound using approved maximum weight and fee range; no reconstruction of confidential contributors.

## Data and decision time
Domain fields: security_id, date, fee, weight, approved peer cohort, coverage, own contribution, fee convention. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Peer snapshots as originally disseminated, not revised constituents; exclude evaluated participant only when permitted.

- [Public foundation](https://www.sec.gov/data-research/sec-markets-data/form-n-port-data-sets) — Quarterly bulk postings of public fund holdings; not loan-level live exposure.
- [Public foundation](https://developer.finra.org/docs) — Consolidated short interest dataset available by 4:40pm ET on publication date; not locate request history.
Licensed: Licensed anonymized benchmark and composition metadata. Permissioned: Own approved contribution and benchmark contract rights.

## Methods and evaluation
Primary gate (preregister): Leave-one-participant-out benchmark cuts known self-inclusion bias by 50% on independently adjudicated aggregates and improves holdout fee attribution MAE by 10%. Metrics: Bias, MAE, coverage, uncertainty width. Compare Published aggregate benchmark vs Leave-one-out matched peer estimator vs Partial-identification hierarchical benchmark with contributor uncertainty with identical eligible universe, timestamp and execution constraints; include no-action control when applicable. Use walk-forward folds, embargo overlapping targets, untouched final holdout and time/entity block bootstrap; report confidence intervals and multiplicity-adjusted evidence across tested variants. Reject if primary threshold not met, material hard constraint breach, or performance vanishes under realistic costs. Negative fixtures: Single contributor, unknown weights, cash rebate sign mismatch. Shadow mode 30 decision days (or >=2 full release cycles for quarterly/seasonal data plus enough historical independent events), no execution, human adjudication; insufficient sample = BLOCKED.

## Economics and feasibility
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $120k; launch month 5; annual net operating benefit $100k, assumption 500 annual attribution investigations × $200 net saved effort. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = +31.9%; 50% realization -34.0%; zero benefit −100%; break-even annual benefit $75.8k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.
Difficulty/feasibility: Medium-high / conditional on benchmark rights. Publication contribution: Benchmark contamination and incentive-neutral evaluation; academic novelty unproven. Archive distinction: Prior fee sample-selection adjusts which observations are available; this targets own-contribution mechanical contamination.

## Architecture and status
Propose Python adapter, feature builder, baseline/candidate, evaluator and audit manifest using numpy, polars, statsmodels; shared PIT/source/economics modules. BLOCKED for empirical validation: Licensed anonymized benchmark and composition metadata; Own approved contribution and benchmark contract rights. No entitlement, data licence, code, dependency lock, model fit, test, shadow run or production deployment verified. Synthetic fixtures may be constructed separately; no financial inference from them.

[Specification](SPEC.md) · [Evaluation](EVALS.md) · [Handoff](HANDOFF.md) · [Sources](SOURCES.md)
