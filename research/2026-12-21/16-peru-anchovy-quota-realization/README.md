# 16 — Peru Anchovy Quota Realization and Fishmeal Feed-Cost Risk

**B — Domestic/global quant | Peru fisheries / global aquaculture equities | Priority 92/100 | Proposal only**

## Problem and value
Allowable catch is not realized fishmeal output; closures, catch rates and conversion yields constrain physical supply. Decision value: $425m hypothetical monitored feed-cost exposure × 2 bp net annual value (hypothetical).

## Hypothesis and mathematics
Closure-adjusted supply forecasts improve seasonal fishmeal import-cost MAE by 10% versus quota-only baseline.

Q_real=min(Q_quota,sum_d open_d c_d), F=eta Q_real with eta in physically verified yield range. Forecast landed catch rates c_d, open indicator known at cutoff; future closures scenario draws. Feed cost C_i=Fmeal_price × exposure_i; prices not assumed linear in supply.

## Data and decision time
Domain fields: season, region, quota_version, closure notice time, catch tonnes, yield, fishmeal price, importer exposure. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Use original quota/closure announcements and released catches; no subsequent closure or final catch in features.

- [Public foundation](https://www.gob.pe/institucion/produce/noticias/1373721-produce-autoriza-inicio-de-la-primera-temporada-de-pesca-de-anchoveta-con-una-cuota-de-1-91-millones-de-toneladas) — Apr 1 2026 north-central first-season allowable catch announcement; quota is not realized landings.
- [Public foundation](https://www.gob.pe/institucion/produce/noticias/1384773-produce-fortalece-la-sostenibilidad-de-la-anchoveta-mediante-monitoreo-en-tiempo-real-y-cierres-preventivos) — Apr 28 notice discusses adaptive temporary closures and reported landings; preserve announcement versions.
- [Public foundation](https://dataweb.usitc.gov/) — Public aggregate trade and tariff data; June revisions and no firm-level transactions.
Licensed: Fishmeal spot/contracts and feed company consumption. Permissioned: Approved commodity hedging constraints/exposures.

## Methods and evaluation
Primary gate (preregister): Closure-adjusted supply forecasts improve seasonal fishmeal import-cost MAE by 10% versus quota-only baseline. Metrics: Supply MAE, import-cost MAE, mass-balance violations. Compare Announced quota × historical average yield vs Constrained cumulative catch state model vs Stochastic seasonal closure and yield model with identical eligible universe, timestamp and execution constraints; include no-action control when applicable. Use walk-forward folds, embargo overlapping targets, untouched final holdout and time/entity block bootstrap; report confidence intervals and multiplicity-adjusted evidence across tested variants. Reject if primary threshold not met, material hard constraint breach, or performance vanishes under realistic costs. Negative fixtures: Quota change, juvenile closure, unit mismatch, missing catch not zero. Shadow mode 30 decision days (or >=2 full release cycles for quarterly/seasonal data plus enough historical independent events), no execution, human adjudication; insufficient sample = BLOCKED.

## Economics and feasibility
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $135k; launch month 7; annual net operating benefit $85k, assumption $425m hypothetical monitored feed-cost exposure × 2 bp net annual value. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = -10.8%; 50% realization -55.4%; zero benefit −100%; break-even annual benefit $95.3k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.
Difficulty/feasibility: High / medium public physical research. Publication contribution: Quota realization and policy-driven physical supply bounds; academic novelty unproven. Archive distinction: Nickel processing focuses conversion capacity; this examines renewable harvest quotas and adaptive closures.

## Architecture and status
Propose Python adapter, feature builder, baseline/candidate, evaluator and audit manifest using scipy, statsmodels, polars; shared PIT/source/economics modules. BLOCKED for empirical validation: Fishmeal spot/contracts and feed company consumption; Approved commodity hedging constraints/exposures. No entitlement, data licence, code, dependency lock, model fit, test, shadow run or production deployment verified. Synthetic fixtures may be constructed separately; no financial inference from them.

[Specification](SPEC.md) · [Evaluation](EVALS.md) · [Handoff](HANDOFF.md) · [Sources](SOURCES.md)
