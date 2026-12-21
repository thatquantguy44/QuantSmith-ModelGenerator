# 09 — Treasury Reopening Settlement Supply Shock to Specialness

**A — Securities finance | US Treasury repo | Priority 89/100 | Proposal only**

## Problem and value
Auction announcement and settlement expand issue float at different times, potentially changing specific-issue financing scarcity. Decision value: $500m hypothetical financed exposure × 2 bp net annual decision value (hypothetical).

## Hypothesis and mathematics
A settlement-phase reopening model reduces five-day specialness MAE by 10% over age, tenor and lagged specialness alone.

Define x_it=Q_reopen_i/F_i,t-1, known at announcement or auction result as appropriate. Panel local projection y_i,t+h-y_i,t-1=alpha_i+delta_t+beta_h x_it+gamma_h Z_it+epsilon, separate announce, auction, settlement windows; y=GC-specific rate bp. Matched controls exclude overlapping auctions; no causal claim absent pretrends.

## Data and decision time
Domain fields: CUSIP, announcement/result/issue timestamps, offered/accepted par, outstanding float, GC and specific repo quote. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Future settlement calendar known at announcement; accepted amount only after result; settlement completion not assumed before issue.

- [Public foundation](https://www.treasurydirect.gov/auctions/when-auctions-happen/schedule-auction-reopenings/) — Reopening increases outstanding amount under existing CUSIP; auction and issue dates differ.
- [Public foundation](https://www.treasurydirect.gov/auctions/announcements-data-results/announcement-results-press-releases/) — Historical auction announcements/results archive; bidder categories need field verification.
- [Public foundation](https://www.financialresearch.gov/short-term-funding-monitor/datasets/repo/) — Preliminary 3pm ET; cleared usually one-day lag, triparty two; confidentiality suppression.
Licensed: CUSIP repo executable quotes and float reference. Permissioned: Approved financing limits and realized execution costs.

## Methods and evaluation
Primary gate (preregister): A settlement-phase reopening model reduces five-day specialness MAE by 10% over age, tenor and lagged specialness alone. Metrics: MAE, pretrend/placebo, net spread after bid/ask and fees. Compare Age/tenor fixed effects and trailing specialness vs Matched event panel with local projections vs Staggered event study and partial pooling with identical eligible universe, timestamp and execution constraints; include no-action control when applicable. Use walk-forward folds, embargo overlapping targets, untouched final holdout and time/entity block bootstrap; report confidence intervals and multiplicity-adjusted evidence across tested variants. Reject if primary threshold not met, material hard constraint breach, or performance vanishes under realistic costs. Negative fixtures: Anticipation, unscheduled reopening, simultaneous buybacks, no quote. Shadow mode 30 decision days (or >=2 full release cycles for quarterly/seasonal data plus enough historical independent events), no execution, human adjudication; insufficient sample = BLOCKED.

## Economics and feasibility
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $145k; launch month 7; annual net operating benefit $100k, assumption $500m hypothetical financed exposure × 2 bp net annual decision value. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = -2.3%; 50% realization -51.1%; zero benefit −100%; break-even annual benefit $102.4k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.
Difficulty/feasibility: High / medium conditional on issue rates. Publication contribution: Supply shocks using same-CUSIP issuance phases; academic novelty unproven. Archive distinction: Treasury buybacks remove supply; when-issued project handles uncertain commitments; this studies add-on supply on existing issue.

## Architecture and status
Propose Python adapter, feature builder, baseline/candidate, evaluator and audit manifest using linearmodels, statsmodels, polars; shared PIT/source/economics modules. BLOCKED for empirical validation: CUSIP repo executable quotes and float reference; Approved financing limits and realized execution costs. No entitlement, data licence, code, dependency lock, model fit, test, shadow run or production deployment verified. Synthetic fixtures may be constructed separately; no financial inference from them.

[Specification](SPEC.md) · [Evaluation](EVALS.md) · [Handoff](HANDOFF.md) · [Sources](SOURCES.md)
