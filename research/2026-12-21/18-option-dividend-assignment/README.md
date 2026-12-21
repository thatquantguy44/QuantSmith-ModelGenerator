# 18 — American Option Dividend Assignment Liquidity Risk

**B — Domestic/global quant | US equity options | Priority 90/100 | Proposal only**

## Problem and value
Short option exposure may turn into a stock and cash obligation before expiry; moneyness alone misses dividend incentives and allocation uncertainty. Decision value: $500m hypothetical option-related liquidity exposure × 2 bp net annual value (hypothetical).

## Hypothesis and mathematics
Dividend-aware exercise hazard cuts unexpected assignment cash-flow RMSE by 10% at fixed hedge carry versus moneyness rule.

For call, exercise advantage A=(S-K)^+-C_cont where C_cont from dividend-aware tree; estimate p=logit^{-1}(beta0+beta1 A+beta2 days_to_ex). For short n contracts multiplier m, assigned Q=m Binomial(n,p) is initial approximation; cash/stock obligations by side; optimize liquidity buffer under ES constraint, allow clustered assignment.

## Data and decision time
Domain fields: contract_id, style, strike, expiry, multiplier, spot, dividend announcement/version, executable quote, exercise/assignment outcome. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Dividend only after announced; option quotes before cutoff; actual assignment delivered later used only as outcome.

- [Public foundation](https://www.optionseducation.org/optionsoverview/exercising-options) — American-style contracts may be exercised before expiration; dividend and broker cutoff matter.
- [Public foundation](https://www.optionseducation.org/referencelibrary/faq/options-assignment) — Assignment is not deterministically inferable from moneyness; clearing and firm allocation differ.
Licensed: Historical option surfaces and dividends. Permissioned: Approved assignment and inventory records plus liquidity budget.

## Methods and evaluation
Primary gate (preregister): Dividend-aware exercise hazard cuts unexpected assignment cash-flow RMSE by 10% at fixed hedge carry versus moneyness rule. Metrics: Brier, cash-flow RMSE, ES breach, carry. Compare ITM and days-to-expiry threshold vs Dividend-adjusted tree plus calibrated hazard vs Hierarchical clustered assignment distribution and robust liquidity buffer with identical eligible universe, timestamp and execution constraints; include no-action control when applicable. Use walk-forward folds, embargo overlapping targets, untouched final holdout and time/entity block bootstrap; report confidence intervals and multiplicity-adjusted evidence across tested variants. Reject if primary threshold not met, material hard constraint breach, or performance vanishes under realistic costs. Negative fixtures: European exercise style, special dividend adjustment, early exercise despite OTM, correlated assignment. Shadow mode 30 decision days (or >=2 full release cycles for quarterly/seasonal data plus enough historical independent events), no execution, human adjudication; insufficient sample = BLOCKED.

## Economics and feasibility
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $145k; launch month 7; annual net operating benefit $100k, assumption $500m hypothetical option-related liquidity exposure × 2 bp net annual value. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = -2.3%; 50% realization -51.1%; zero benefit −100%; break-even annual benefit $102.4k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.
Difficulty/feasibility: High / medium assignment data gate. Publication contribution: Linking exercise economics to operational cash risk; academic novelty unproven. Archive distinction: Prior volatility and dispersion work focuses hedge pricing; this addresses realized assignment obligations.

## Architecture and status
Propose Python adapter, feature builder, baseline/candidate, evaluator and audit manifest using numpy, scipy, statsmodels; shared PIT/source/economics modules. BLOCKED for empirical validation: Historical option surfaces and dividends; Approved assignment and inventory records plus liquidity budget. No entitlement, data licence, code, dependency lock, model fit, test, shadow run or production deployment verified. Synthetic fixtures may be constructed separately; no financial inference from them.

[Specification](SPEC.md) · [Evaluation](EVALS.md) · [Handoff](HANDOFF.md) · [Sources](SOURCES.md)
