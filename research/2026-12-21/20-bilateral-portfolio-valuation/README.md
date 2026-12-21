# 20 — Bilateral Portfolio Position Valuation Residual and Flow Bounds

**B — Domestic/global quant | Global developed/emerging equity and bond allocation | Priority 88/100 | Proposal only**

## Problem and value
Changes in international portfolio positions mix valuation, currency, transactions and other adjustments; treating changes as flows misstates exposure. Decision value: $425m hypothetical monitored international exposure × 2 bp annual decision benefit (hypothetical).

## Hypothesis and mathematics
Valuation-aware residual improves next-report-period external equity/debt exposure forecast MAE by 10% versus raw position changes.

For bilateral position P_ab,t in reporting currency, residual F*=P_t-P_t-1(1+r_local)(1+r_fx); r are compatible asset and FX returns, not exact holdings returns. Bound F* across plausible duration/asset mixes; other adjustments remain unidentified. Aggregate only non-overlapping economy pairs.

## Data and decision time
Domain fields: holder_economy, issuer_economy, asset_class, position, valuation_currency, release_vintage, return proxies. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Use semiannual/annual observations only after IMF publication; December 2025 availability update Oct 7 2026; returns within reference window known at report publication.

- [Public foundation](https://data.imf.org/en/Datasets/PIP) — Former CPIS: bilateral portfolio positions by equity/debt type; December 2025 availability update Oct 7 2026; positions not flows.
- [Public foundation](https://www.mof.go.jp/english/policy/international_policy/reference/itn_transactions_in_securities/) — Weekly designated-investor data; Dec 17 2026 release listed; sign convention reversed from Jan 2014.
Licensed: Country total return indices, sovereign bond duration and FX. Permissioned: Approved country exposure and decision usage.

## Methods and evaluation
Primary gate (preregister): Valuation-aware residual improves next-report-period external equity/debt exposure forecast MAE by 10% versus raw position changes. Metrics: Position forecast MAE, interval coverage, aggregation reconciliation. Compare Raw position change and lagged position vs Valuation-adjusted bounded residual panel vs Hierarchical holdings return decomposition with interval uncertainty with identical eligible universe, timestamp and execution constraints; include no-action control when applicable. Use walk-forward folds, embargo overlapping targets, untouched final holdout and time/entity block bootstrap; report confidence intervals and multiplicity-adjusted evidence across tested variants. Reject if primary threshold not met, material hard constraint breach, or performance vanishes under realistic costs. Negative fixtures: Mirror double counting, FX sign, missing positions, offshore residence versus nationality. Shadow mode 30 decision days (or >=2 full release cycles for quarterly/seasonal data plus enough historical independent events), no execution, human adjudication; insufficient sample = BLOCKED.

## Economics and feasibility
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $130k; launch month 6; annual net operating benefit $85k, assumption $425m hypothetical monitored international exposure × 2 bp annual decision benefit. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = -1.9%; 50% realization -51.0%; zero benefit −100%; break-even annual benefit $86.7k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.
Difficulty/feasibility: High / high public structural analysis; flow attribution limited. Publication contribution: Partial identification of cross-border position changes; academic novelty unproven. Archive distinction: Prior COFER is official FX reserve allocation; offshore issuance nationality is liabilities; this addresses bilateral investor portfolio assets valuation residual.

## Architecture and status
Propose Python adapter, feature builder, baseline/candidate, evaluator and audit manifest using numpy, scipy, statsmodels, polars; shared PIT/source/economics modules. BLOCKED for empirical validation: Country total return indices, sovereign bond duration and FX; Approved country exposure and decision usage. No entitlement, data licence, code, dependency lock, model fit, test, shadow run or production deployment verified. Synthetic fixtures may be constructed separately; no financial inference from them.

[Specification](SPEC.md) · [Evaluation](EVALS.md) · [Handoff](HANDOFF.md) · [Sources](SOURCES.md)
