# 10 — Post-Maturity Pledge Release Latency and Reuse Readiness

**A — Securities finance | US collateral financing | Priority 88/100 | Proposal only**

## Problem and value
A repo maturity or margin withdrawal request does not ensure that collateral is immediately free for a new transaction. Decision value: 1,000 avoidable replacement/idle incidents × $100 net per year (hypothetical).

## Hypothesis and mathematics
Release-aware forecasts reduce false available inventory by 30% and weighted idle collateral value-hours by 10% at zero unauthorized allocations.

For lot i, T_i=confirmed release time minus eligible maturity/request time. Estimate P(T_i<=h|X). Define available A_i(t)=q_i 1{confirmed legal release by t}; recommendations may forecast readiness but execution requires A_i. Optimize planning cost of idle value-hours plus contingent replacement fees.

## Data and decision time
Domain fields: lot_id, obligation_id, maturity_at, withdrawal_request_at, confirmation_at, restriction_status, balance. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Decision at maturity/request; only final confirmations unlock inventory; late amendments update state prospectively.

- [Public foundation](https://dtcclearning.com/products-and-services/fixed-income-clearing/clearing-fund-management-cfm.html) — FICC deposit/withdrawal/substitution interface is documented; member records are not public.
- [Public foundation](https://dtcclearning.com/products-and-services/fixed-income-clearing/gsd/dvp-service/8199-dvp-repo-collateral-substitutions.html) — DVP repo collateral substitution is subject to communication and availability rules.
Licensed: Custody SLA and market carry curves. Permissioned: Approved custody release logs and legal rights.

## Methods and evaluation
Primary gate (preregister): Release-aware forecasts reduce false available inventory by 30% and weighted idle collateral value-hours by 10% at zero unauthorized allocations. Metrics: Brier, false-ready rate, idle USD-hours, zero illegal allocations. Compare Assume maturity releases collateral vs Survival model plus hard availability state machine vs Semi-Markov release process with constrained preplanning with identical eligible universe, timestamp and execution constraints; include no-action control when applicable. Use walk-forward folds, embargo overlapping targets, untouched final holdout and time/entity block bootstrap; report confidence intervals and multiplicity-adjusted evidence across tested variants. Reject if primary threshold not met, material hard constraint breach, or performance vanishes under realistic costs. Negative fixtures: Maturity without release, rejected withdrawal, collateral reuse rights unclear. Shadow mode 30 decision days (or >=2 full release cycles for quarterly/seasonal data plus enough historical independent events), no execution, human adjudication; insufficient sample = BLOCKED.

## Economics and feasibility
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $115k; launch month 4; annual net operating benefit $100k, assumption 1,000 avoidable replacement/idle incidents × $100 net per year. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = +44.9%; 50% realization -27.5%; zero benefit −100%; break-even annual benefit $69.0k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.
Difficulty/feasibility: Medium / high synthetic, conditional live. Publication contribution: Post-obligation latency as inventory friction; academic novelty unproven. Archive distinction: Prior reservation proof enforces exclusivity; this predicts release latency without relaxing invariant.

## Architecture and status
Propose Python adapter, feature builder, baseline/candidate, evaluator and audit manifest using lifelines, simpy, hypothesis; shared PIT/source/economics modules. BLOCKED for empirical validation: Custody SLA and market carry curves; Approved custody release logs and legal rights. No entitlement, data licence, code, dependency lock, model fit, test, shadow run or production deployment verified. Synthetic fixtures may be constructed separately; no financial inference from them.

[Specification](SPEC.md) · [Evaluation](EVALS.md) · [Handoff](HANDOFF.md) · [Sources](SOURCES.md)
