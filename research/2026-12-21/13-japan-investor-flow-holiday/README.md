# 13 — Japan Foreign Securities Flow Holiday and Sign Harmonization

**B — Domestic/global quant | Japan FX and global rates | Priority 95/100 | Proposal only**

## Problem and value
Weekly cross-border transaction totals vary with trading-day count, reporting coverage and historical sign conventions. Decision value: $425m hypothetical hedge exposure × 2 bp net annual value (hypothetical).

## Hypothesis and mathematics
Calendar- and sign-normalized flow innovations lower one-week USD/JPY realized-volatility RMSE by 10% versus raw weekly flow and volatility history.

Normalize f_t=s_t F_t/n_t where s is published sign convention, n actual eligible business days; z_t=(f_t-rolling median)/MAD with training-only seasonal groups. Fit log RV_t+1=alpha+beta z_t+gamma log RV_t. Reject n=0 or incompatible coverage.

## Data and decision time
Domain fields: report_date, period_start/end, transaction category, flow JPY, sign regime, holiday count, FX observations. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Weekly release after official publication, Dec 17 report available; never use later revisions or full current-week prices.

- [Public foundation](https://www.mof.go.jp/english/policy/international_policy/reference/itn_transactions_in_securities/) — Weekly designated-investor data; Dec 17 2026 release listed; sign convention reversed from Jan 2014.
Licensed: Executable USDJPY/forward quotes. Permissioned: Approved hedge exposures and realized costs.

## Methods and evaluation
Primary gate (preregister): Calendar- and sign-normalized flow innovations lower one-week USD/JPY realized-volatility RMSE by 10% versus raw weekly flow and volatility history. Metrics: RMSE, calibration, holiday holdout and cost sensitivity. Compare Raw weekly net flow plus lagged RV vs Calendar-normalized robust regression vs Hierarchical mixed-frequency investor-type model where available with identical eligible universe, timestamp and execution constraints; include no-action control when applicable. Use walk-forward folds, embargo overlapping targets, untouched final holdout and time/entity block bootstrap; report confidence intervals and multiplicity-adjusted evidence across tested variants. Reject if primary threshold not met, material hard constraint breach, or performance vanishes under realistic costs. Negative fixtures: Pre-2014 sign inversion, holiday shortened week, revision, investor coverage changes. Shadow mode 30 decision days (or >=2 full release cycles for quarterly/seasonal data plus enough historical independent events), no execution, human adjudication; insufficient sample = BLOCKED.

## Economics and feasibility
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $105k; launch month 5; annual net operating benefit $85k, assumption $425m hypothetical hedge exposure × 2 bp net annual value. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = +28.2%; 50% realization -35.9%; zero benefit −100%; break-even annual benefit $66.3k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.
Difficulty/feasibility: Medium / high public prototype. Publication contribution: Calendar-induced measurement error in cross-border flows; academic novelty unproven. Archive distinction: Prior FX intervention and reserve allocation projects focus different actors/flows; this is weekly designated-investor transaction normalization.

## Architecture and status
Propose Python adapter, feature builder, baseline/candidate, evaluator and audit manifest using polars, statsmodels, exchange-calendars; shared PIT/source/economics modules. BLOCKED for empirical validation: Executable USDJPY/forward quotes; Approved hedge exposures and realized costs. No entitlement, data licence, code, dependency lock, model fit, test, shadow run or production deployment verified. Synthetic fixtures may be constructed separately; no financial inference from them.

[Specification](SPEC.md) · [Evaluation](EVALS.md) · [Handoff](HANDOFF.md) · [Sources](SOURCES.md)
