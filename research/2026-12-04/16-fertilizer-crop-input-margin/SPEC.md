# SPEC — Cross-Border Fertilizer Cost Shock and Crop Input Margin
QMG-20261204-16 | B — Domestic/global quant | Brazil, India and US agricultural commodity/equity exposures | Draft v0.1

## Problem and decision
Crop prices can rise while farmer economics deteriorate because fertilizer input costs move independently. Quantify fertilizer-sensitive crop margins and hedge input/output exposure jointly.

## Falsifiable H1
Lagged fertilizer-cost intensity improves seasonal crop-margin forecast MAE by 10% compared with crop price alone.
H0: no incremental out-of-sample decision value versus feasible baseline.

## Mathematics
```text
M_c=Y_c*P_c-sum_n a_cn*F_n-C_c; Y yield per hectare, P crop price, a nutrient kg/ha, F cost per kg, C other costs; freeze input mix pre-season; hedge lots constrained by exposure and liquidity.
``

## Data and clock
Grain: crop × country × season × release vintage. Required: World Bank fertilizer and crop price series, historical crop input coefficients, harvest/yield, FX, local basis and transport costs. Monthly public price vintage after release; pre-season nutrient weights; annual USDA values not current foreign application rates. Persist observed_at, published_at, available_at, ingest_at, immutable vintage, source, license, units and timezone; available_at <= decision_at. Missing timestamps block affected evaluation.

## Baseline / model / advanced
- Baseline: Crop-price-only margin proxy.
- Candidate: Structural input-output margin scenario with lagged procurement.
- Advanced: Bayesian hierarchical pass-through and stochastic input substitution.
- Evaluation: Margin MAE, hedge ES, sensitivity to input price, FX and yield.
- Go/no-go: 10% improvement with pre-season data; zero invented foreign nutrient quantities; no trading claim absent executable inputs.
- Main risk: World Bank benchmark differs from farmgate cost; annual weights, subsidies and currency distort pass-through.
- Negative tests: Zero fertilizer exposure, outdated price survey rejected, exchange conversion, yield drought.

## Capacity, economics and publication
Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $150k; annual operating benefit after direct incremental execution costs $80k; launch delay 6 months; benefit accrued uniformly for 18 months = $120.0k. Net project ROI=(benefit−cost)/cost=-20.0%; half-benefit sensitivity -60.0%; zero benefit −100%. Lever: improved input/output risk decisions. $40m illustrative agricultural exposure × 20 bps annual net decision benefit = $80k; local contracts and liquidity must be verified. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.
Difficulty: Medium-high. Production feasibility: Medium; local coefficients are a key blocker. Publication potential: Agricultural production economics and hedging; novelty against papers unproven. Archive comparison: Prior monsoon and water/crop basis addressed weather and yield; this studies nutrient cost pass-through and joint input margin, not rainfall.

## Source ladder
- [World Bank commodity prices](https://www.worldbank.org/en/research/commodity-markets) — Monthly/annual Pink Sheet prices; not executable forward quotes. (page checked 2026-12-04).
- [USDA fertilizer use and price documentation](https://www.ers.usda.gov/data-products/fertilizer-use-and-price/documentation-and-data-sources) — Annual use data; historical US fertilizer price survey discontinued in 2014, so use modern price proxies separately. (page checked 2026-12-04).
- [US Census international trade API](https://www.census.gov/data/developers/data-sets/international-trade.html) — Monthly commodity/port trade tables; key required; release/revision and rights gates. (page checked 2026-12-04).
Licensed: Licensed local fertilizer/farmgate quotes and crop futures. Permissioned: Approved procurement exposure or portfolio if shadow-tested. No raw data downloaded or redistribution rights established; official reference links do not imply sufficient granular data.

## Requirements / acceptance
- REQ-01: schema at crop × country × season × release vintage; AC-01: reject unavailable/revised-forward observations and unit mismatches.
- REQ-02: implement Crop-price-only margin proxy; AC-02: reconcile synthetic baseline and decision costs, with matched feasible opportunities.
- REQ-03: implement Structural input-output margin scenario with lagged procurement; AC-03: reproduce frozen holdout and meet gate: 10% improvement with pre-season data; zero invented foreign nutrient quantities; no trading claim absent executable inputs.
- REQ-04: emit Margin MAE, hedge ES, sensitivity to input price, FX and yield; AC-04: quantify uncertainty, capacity and negative scenarios, not only means.
- NFR-01: deterministic replay with config/data hashes; AC-05: repeat identical synthetic run, check Zero fertilizer exposure, outdated price survey rejected, exchange conversion, yield drought.
- NFR-02: fail closed on unauthorized rights/data and action; AC-06: no restricted data in artifacts and no unapproved actions.

Non-goals: live orders, legal certification, empirical claims from public proxies, or automated production approval.
