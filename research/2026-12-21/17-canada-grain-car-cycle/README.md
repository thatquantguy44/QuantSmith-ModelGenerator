# 17 — Canadian Grain Rail Car-Cycle Congestion and Prairie Basis

**B — Domestic/global quant | Canada grain / rail equities | Priority 91/100 | Proposal only**

## Problem and value
Rail car circulation time can limit throughput even with adequate grain stocks; aggregate exports may miss transport bottlenecks. Decision value: $450m hypothetical annual exposure × 2 bp net decision value (hypothetical).

## Hypothesis and mathematics
Car-cycle-derived throughput pressure improves next-month prairie cash-to-futures basis MAE by 10% versus inventory/seasonality.

K_t=N_t q/T_t tonnes/day, N available cars, q tonnes/car, T cycle days; slack G_t=max(0,D_t-K_t). Regress basis on lagged G and storage/price controls; bound K if N or q unavailable; no inference of shipment availability from allocated cars alone.

## Data and decision time
Domain fields: crop_week, reported car cycles, cars in service or proxy, load factor, shipments, stocks, regional cash prices. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Use published weekly/monthly reports; Dec 16 week 18 release is eligible; never interpolate unpublished weeks backward.

- [Public foundation](https://www.grainmonitor.ca/) — Dec 16 2026 weekly update for crop week 18 lists inventories, rail allocation and shipments; archive original release.
Licensed: Licensed cash bids, futures, freight and car data. Permissioned: Approved hedging volume and execution costs.

## Methods and evaluation
Primary gate (preregister): Car-cycle-derived throughput pressure improves next-month prairie cash-to-futures basis MAE by 10% versus inventory/seasonality. Metrics: MAE, directional basis error, regime robustness, net hedge costs. Compare Seasonal basis and regional inventory model vs Physical throughput proxy and error correction vs Queueing/state-space model with uncertain available fleet with identical eligible universe, timestamp and execution constraints; include no-action control when applicable. Use walk-forward folds, embargo overlapping targets, untouched final holdout and time/entity block bootstrap; report confidence intervals and multiplicity-adjusted evidence across tested variants. Reject if primary threshold not met, material hard constraint breach, or performance vanishes under realistic costs. Negative fixtures: Weather disruption, double-counted cars, cycle zero, crop-year rollover. Shadow mode 30 decision days (or >=2 full release cycles for quarterly/seasonal data plus enough historical independent events), no execution, human adjudication; insufficient sample = BLOCKED.

## Economics and feasibility
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $125k; launch month 6; annual net operating benefit $90k, assumption $450m hypothetical annual exposure × 2 bp net decision value. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = +8.0%; 50% realization -46.0%; zero benefit −100%; break-even annual benefit $83.3k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.
Difficulty/feasibility: Medium-high / high aggregate prototype; basis licensing. Publication contribution: Transport capacity cycle versus inventory; academic novelty unproven. Archive distinction: Earlier wheat inspections and shipping connectivity used trade flow; this isolates rolling equipment productivity.

## Architecture and status
Propose Python adapter, feature builder, baseline/candidate, evaluator and audit manifest using polars, statsmodels, scipy; shared PIT/source/economics modules. BLOCKED for empirical validation: Licensed cash bids, futures, freight and car data; Approved hedging volume and execution costs. No entitlement, data licence, code, dependency lock, model fit, test, shadow run or production deployment verified. Synthetic fixtures may be constructed separately; no financial inference from them.

[Specification](SPEC.md) · [Evaluation](EVALS.md) · [Handoff](HANDOFF.md) · [Sources](SOURCES.md)
