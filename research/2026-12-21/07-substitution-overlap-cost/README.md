# 07 — Repo Substitution In-Flight Collateral Overlap Cost

**A — Securities finance | US DVP and bilateral repo | Priority 91/100 | Proposal only**

## Problem and value
Replacement collateral may be reserved before original collateral is confirmed released, temporarily increasing encumbrance. Decision value: $550m average annual-equivalent avoidable encumbrance × 2 bp net carry (hypothetical).

## Hypothesis and mathematics
Reduce overlap-value-hours by 15% at equal completed substitutions and zero incremental coverage deficits.

For substitution k, O_k=int max(0,V_old_enc(t)+V_new_enc(t)-R_k(t))dt in USD-hours relative to required encumbrance R; minimize sum_k c_k O_k/(365*24)+transfer fees, c annual opportunity rate. Coverage and authorized release remain hard constraints.

## Data and decision time
Domain fields: substitution_id, original_lot, replacement_lot, reserve/settle/release times, coverage, transfer fee, cutoffs. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Only confirmed release/settlement states and available cutoff rules; no assumed instant swap.

- [Public foundation](https://dtcclearning.com/products-and-services/fixed-income-clearing/gsd/dvp-service/8199-dvp-repo-collateral-substitutions.html) — DVP repo collateral substitution is subject to communication and availability rules.
- [Public foundation](https://dtcclearning.com/products-and-services/fixed-income-clearing/clearing-fund-management-cfm.html) — FICC deposit/withdrawal/substitution interface is documented; member records are not public.
Licensed: Service rules, market carry quotes. Permissioned: Authorized substitution event history and inventory.

## Methods and evaluation
Primary gate (preregister): Reduce overlap-value-hours by 15% at equal completed substitutions and zero incremental coverage deficits. Metrics: Overlap USD-hours, carry cost, completion rate, coverage. Compare First-available replacement and immediate reservation vs Event replay plus feasible start-time optimization vs Scenario scheduling with tail completion times with identical eligible universe, timestamp and execution constraints; include no-action control when applicable. Use walk-forward folds, embargo overlapping targets, untouched final holdout and time/entity block bootstrap; report confidence intervals and multiplicity-adjusted evidence across tested variants. Reject if primary threshold not met, material hard constraint breach, or performance vanishes under realistic costs. Negative fixtures: Late original release, replacement fail, duplicate events, missing finality. Shadow mode 30 decision days (or >=2 full release cycles for quarterly/seasonal data plus enough historical independent events), no execution, human adjudication; insufficient sample = BLOCKED.

## Economics and feasibility
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $130k; launch month 5; annual net operating benefit $110k, assumption $550m average annual-equivalent avoidable encumbrance × 2 bp net carry. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = +34.0%; 50% realization -33.0%; zero benefit −100%; break-even annual benefit $82.1k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.
Difficulty/feasibility: Medium-high / high synthetic, conditional live. Publication contribution: Quantifying path-dependent collateral encumbrance; academic novelty unproven. Archive distinction: Prior lot substitution optimizes asset choice; right valuation prices option at inception; this optimizes transient overlap conditional on replacement.

## Architecture and status
Propose Python adapter, feature builder, baseline/candidate, evaluator and audit manifest using simpy, ortools, polars; shared PIT/source/economics modules. BLOCKED for empirical validation: Service rules, market carry quotes; Authorized substitution event history and inventory. No entitlement, data licence, code, dependency lock, model fit, test, shadow run or production deployment verified. Synthetic fixtures may be constructed separately; no financial inference from them.

[Specification](SPEC.md) · [Evaluation](EVALS.md) · [Handoff](HANDOFF.md) · [Sources](SOURCES.md)
