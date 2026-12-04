# SPEC — US Regional Propane Inventory Segmentation and Location Basis
QMG-20261204-14 | B — Domestic/global quant | US Gulf Coast, Midwest, Northeast; commodity spreads | Draft v0.1

## Problem and decision
National propane inventories mask regional shortages and transfer capacity constraints. Size regional price-basis hedges and procurement contingency limits.

## Falsifiable H1
PADD-specific stock surprises conditional on transport proxies improve weekly location-basis MAE by 10% over US aggregate stocks.
H0: no incremental out-of-sample decision value versus feasible baseline.

## Mathematics
```text
B_ab=P_a-P_b; x_a=(stocks_a-seasonal_mean_a)/seasonal_sd_a; Bhat=alpha+beta(x_a-x_b)+gamma transport_proxy; hedge volume <= documented consumption and executable liquidity.
``

## Data and clock
Grain: PADD × weekly release vintage × location quote. Required: EIA regional propane stocks, location price quotes, transport proxy, temperature/calendar controls, revised release snapshots. Use weekly publication timestamp, not week-ending date; hedge after release and quote refresh. Persist observed_at, published_at, available_at, ingest_at, immutable vintage, source, license, units and timezone; available_at <= decision_at. Missing timestamps block affected evaluation.

## Baseline / model / advanced
- Baseline: National stock z-score and seasonal basis.
- Candidate: Location-pair error correction with regional stock shocks.
- Advanced: Physical flow constrained state-space model with latent bottleneck.
- Evaluation: Basis MAE, hedge RMSE, net cost, tail basis risk.
- Go/no-go: 10% lower forecast/hedge error and nonnegative net hedge utility after spreads; block execution without location contracts.
- Main risk: Stocks may not measure usable inventory; pipeline constraints unobserved; seasonal changes.
- Negative tests: Swap PADD labels, no-flow bottleneck, publication lag, zero liquidity.

## Capacity, economics and publication
Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $140k; annual operating benefit after direct incremental execution costs $100k; launch delay 5 months; benefit accrued uniformly for 19 months = $158.3k. Net project ROI=(benefit−cost)/cost=+13.1%; half-benefit sensitivity -43.5%; zero benefit −100%. Lever: reduced regional basis risk. $50m annual hedge exposure × 20 bps net improved basis economics = $100k/year; capacity limited to regional contracts/physical volume. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.
Difficulty: Medium-high. Production feasibility: Medium; quote access required. Publication potential: Spatial commodity economics and inventories; novelty against papers unproven. Archive comparison: Prior oil crack spreads and airline fuel linked refined product supply; this is propane regional inventory segmentation and location basis, not crude/refined margin.

## Source ladder
- [EIA regional propane/propylene weekly stocks](https://www.eia.gov/dnav/pet/pet_stoc_wstk_a_epllpz_saxp_mbbl_w.htm) — Weekly PADD-level inventories in thousand barrels; November 27 observation published later, not on observation date. (page checked 2026-12-04).
- [US Census international trade API](https://www.census.gov/data/developers/data-sets/international-trade.html) — Monthly commodity/port trade tables; key required; release/revision and rights gates. (page checked 2026-12-04).
Licensed: Licensed Mont Belvieu and regional propane quotes/futures, logistics flow data. Permissioned: Approved fuel exposure and contract constraints. No raw data downloaded or redistribution rights established; official reference links do not imply sufficient granular data.

## Requirements / acceptance
- REQ-01: schema at PADD × weekly release vintage × location quote; AC-01: reject unavailable/revised-forward observations and unit mismatches.
- REQ-02: implement National stock z-score and seasonal basis; AC-02: reconcile synthetic baseline and decision costs, with matched feasible opportunities.
- REQ-03: implement Location-pair error correction with regional stock shocks; AC-03: reproduce frozen holdout and meet gate: 10% lower forecast/hedge error and nonnegative net hedge utility after spreads; block execution without location contracts.
- REQ-04: emit Basis MAE, hedge RMSE, net cost, tail basis risk; AC-04: quantify uncertainty, capacity and negative scenarios, not only means.
- NFR-01: deterministic replay with config/data hashes; AC-05: repeat identical synthetic run, check Swap PADD labels, no-flow bottleneck, publication lag, zero liquidity.
- NFR-02: fail closed on unauthorized rights/data and action; AC-06: no restricted data in artifacts and no unapproved actions.

Non-goals: live orders, legal certification, empirical claims from public proxies, or automated production approval.
