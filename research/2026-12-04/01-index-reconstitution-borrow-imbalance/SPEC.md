# SPEC — Index Reconstitution Borrow-Imbalance Event Study
QMG-20261204-01 | A — Securities finance | US equity lending | Draft v0.1

## Problem and decision
Index membership migrations change passive ownership and potential short demand in different directions; net borrow impact is not known. Reserve or release lendable shares around announced membership changes.

## Falsifiable H1
A signed migration-pressure measure improves five-session loan utilization forecast MAE by at least 10% relative to trailing utilization, with no increase in unfilled eligible locates.
H0: no incremental out-of-sample decision value versus feasible baseline.

## Mathematics
```text
D_i = (Qbuy_i - Qsell_i)/float_i; Qbuy and Qsell are estimated passive shares bought/sold from pre-event AUM and weight changes; regress future utilization change on D_i and pre-event borrow pressure; cap reserved shares at eligible inventory.
``

## Data and clock
Grain: security × announcement vintage × session. Required: Membership list vintage, old/new weights, historical float, shares on loan, available shares, fee, eligible locate requests, prices. At 08:00 ET use previous disseminated membership lists and prior-close loan snapshots; December 4 evening update unavailable this morning; decision before market open. Persist observed_at, published_at, available_at, ingest_at, immutable vintage, source, license, units and timezone; available_at <= decision_at. Missing timestamps block affected evaluation.

## Baseline / model / advanced
- Baseline: Trailing 20-session utilization by security.
- Candidate: Local matched event panel with signed flow proxy and pretrend tests.
- Advanced: Regression discontinuity near index thresholds with heterogeneous effects and uncertainty-aware reservation.
- Evaluation: MAE, utilization calibration, eligible fill rate, net fee opportunity cost.
- Go/no-go: 10% lower MAE on held-out reconstitutions and noninferior eligible fill rate; zero inventory violations.
- Main risk: Index eligibility endogeneity and float changes; AUM proxies not actual flows; sparse independent events.
- Negative tests: Placebo announcements; reverse signed flow; exclude final-list edits from earlier runs.

## Capacity, economics and publication
Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $140k; annual operating benefit after direct incremental execution costs $150k; launch delay 5 months; benefit accrued uniformly for 19 months = $237.5k. Net project ROI=(benefit−cost)/cost=+69.6%; half-benefit sensitivity -15.2%; zero benefit −100%. Lever: incremental net fees. Illustration: $500m eligible inventory × 3 bps annual captured incremental revenue = $150k; actual opportunity capped by verified available shares and fee elasticity. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.
Difficulty: Medium-high. Production feasibility: High conditional on licensed history. Publication potential: Empirical asset-pricing and lending microstructure event study; novelty against papers unproven. Archive comparison: Earlier ETF basket shock estimated creation/redemption supply; here the treatment is announced index migration and passive ownership, not basket settlement. Prior forward reservation addressed committed term demand.

## Source ladder
- [FTSE Russell December reconstitution schedule](https://www.lseg.com/en/media-centre/press-releases/ftse-russell/2026/ftse-russell-announces-december-2026-russell-us-indexes-reconstitution-schedule) — September 1 notice schedules preliminary lists November 13 and effective close December 11, 2026; use only list vintages actually published before a decision. (page checked 2026-12-04).
- [FTSE Russell preliminary reconstitution release](https://www.lseg.com/en/media-centre/press-releases/ftse-russell/2026/ftse-russell-begins-december-2026-semi-annual-russell-us-indexes-reconstitution) — Announces updates after market close November 20, 27 and December 4; December 4 close update is not available at morning cutoff. (page checked 2026-12-04).
Licensed: Licensed historical index weights, AUM estimates, market and stock-loan data. Permissioned: Authorized locate/fill and owner availability history. No raw data downloaded or redistribution rights established; official reference links do not imply sufficient granular data.

## Requirements / acceptance
- REQ-01: schema at security × announcement vintage × session; AC-01: reject unavailable/revised-forward observations and unit mismatches.
- REQ-02: implement Trailing 20-session utilization by security; AC-02: reconcile synthetic baseline and decision costs, with matched feasible opportunities.
- REQ-03: implement Local matched event panel with signed flow proxy and pretrend tests; AC-03: reproduce frozen holdout and meet gate: 10% lower MAE on held-out reconstitutions and noninferior eligible fill rate; zero inventory violations.
- REQ-04: emit MAE, utilization calibration, eligible fill rate, net fee opportunity cost; AC-04: quantify uncertainty, capacity and negative scenarios, not only means.
- NFR-01: deterministic replay with config/data hashes; AC-05: repeat identical synthetic run, check Placebo announcements; reverse signed flow; exclude final-list edits from earlier runs.
- NFR-02: fail closed on unauthorized rights/data and action; AC-06: no restricted data in artifacts and no unapproved actions.

Non-goals: live orders, legal certification, empirical claims from public proxies, or automated production approval.
