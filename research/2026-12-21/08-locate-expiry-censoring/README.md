# 08 — Locate Request Expiry Censoring and Latent Demand Lifetime

**A — Securities finance | US stock loan | Priority 90/100 | Proposal only**

## Problem and value
Automated expiry is not proof that borrow demand vanished; treating it as cancellation distorts staffing and reservation decisions. Decision value: 2,000 avoidable misreservations × $50 net annual value (hypothetical).

## Hypothesis and mathematics
Competing-risk model reduces 60-minute active-demand Brier score by 10% versus expiry-as-cancel, verified against independent follow-up labels.

T=min(T_fill,T_cancel,T_admin). Model cause-specific hazard lambda_k(t|X)=lambda_0k(t)exp(beta_k X) for fill/cancel; administrative expiry is right censoring only if conditional independence holds, otherwise sensitivity bounds. Active S(t)=exp(-int(sum_k lambda_k)du). Reserve <= authorized inventory.

## Data and decision time
Domain fields: request_id, open_at, explicit_cancel_at, fill_at, administrative_expiry_at, followup_label, requested_qty. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Feature cutoff at request arrival or decision; subsequent reopen and cancellation are labels, not predictors.

- [Public foundation](https://developer.finra.org/docs) — Consolidated short interest dataset available by 4:40pm ET on publication date; not locate request history.
Licensed: Market borrow supply/fee history if licensed. Permissioned: Approved anonymized request lifecycles and independently labeled followups.

## Methods and evaluation
Primary gate (preregister): Competing-risk model reduces 60-minute active-demand Brier score by 10% versus expiry-as-cancel, verified against independent follow-up labels. Metrics: Integrated Brier, calibration, cost-weighted reservation error. Compare Treat expiry as cancellation vs Competing-risk survival with censored requests vs Joint informative censoring model with partial identification with identical eligible universe, timestamp and execution constraints; include no-action control when applicable. Use walk-forward folds, embargo overlapping targets, untouched final holdout and time/entity block bootstrap; report confidence intervals and multiplicity-adjusted evidence across tested variants. Reject if primary threshold not met, material hard constraint breach, or performance vanishes under realistic costs. Negative fixtures: Expiry followed by fill, duplicate request, informative expiry. Shadow mode 30 decision days (or >=2 full release cycles for quarterly/seasonal data plus enough historical independent events), no execution, human adjudication; insufficient sample = BLOCKED.

## Economics and feasibility
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $130k; launch month 6; annual net operating benefit $100k, assumption 2,000 avoidable misreservations × $50 net annual value. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = +15.4%; 50% realization -42.3%; zero benefit −100%; break-even annual benefit $86.7k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.
Difficulty/feasibility: High / medium; public proxy cannot identify lifetimes. Publication contribution: Administrative censoring in demand estimation; academic novelty unproven. Archive distinction: Forward reserve and locate queue fairness used demand as input; this identifies lifetime/censoring rather than allocation.

## Architecture and status
Propose Python adapter, feature builder, baseline/candidate, evaluator and audit manifest using lifelines, scipy, scikit-learn; shared PIT/source/economics modules. BLOCKED for empirical validation: Market borrow supply/fee history if licensed; Approved anonymized request lifecycles and independently labeled followups. No entitlement, data licence, code, dependency lock, model fit, test, shadow run or production deployment verified. Synthetic fixtures may be constructed separately; no financial inference from them.

[Specification](SPEC.md) · [Evaluation](EVALS.md) · [Handoff](HANDOFF.md) · [Sources](SOURCES.md)
