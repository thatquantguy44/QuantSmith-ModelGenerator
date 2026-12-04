# SPEC — Declared Disaster Exposure and Property Insurer Earnings Jump Risk
QMG-20261204-20 | B — Domestic/global quant | US listed property/casualty insurers, reinsurance and equity options | Draft v0.1

## Problem and decision
Disaster declarations identify affected jurisdictions but are not insured loss estimates; exposure concentration can inform earnings-risk scenarios. Set research alerts and earnings-event risk budgets for insurers with disclosed geographic exposures.

## Falsifiable H1
Exposure-weighted declaration counts improve next-report catastrophe-loss risk Brier score by 10% relative to nationwide declaration counts.
H0: no incremental out-of-sample decision value versus feasible baseline.

## Mathematics
```text
S_i,t=sum_r w_i,r*D_r,t; w pre-event disclosed premium exposure weights, D first public declaration count adjusted by hazard type; logit P(loss_i>threshold)=alpha+beta S+controls; w>=0,sum<=1, residual unknown exposure explicit.
``

## Data and clock
Grain: insurer × state × declaration vintage × reporting period. Required: FEMA declarations/assistance, insurer disclosed geographic premiums, reported catastrophe loss and announcement times, options prices if licensed. Use first publication snapshot, not incident date; hold exposure weights from pre-event filing; label outcomes only after insurer report. Persist observed_at, published_at, available_at, ingest_at, immutable vintage, source, license, units and timezone; available_at <= decision_at. Missing timestamps block affected evaluation.

## Baseline / model / advanced
- Baseline: Nationwide event count plus trailing loss ratio.
- Candidate: Exposure-weighted hierarchical event classifier.
- Advanced: Partial identification of unknown regional exposure plus severity covariates when approved.
- Evaluation: Brier, calibration, tail earnings error, option hedge economics.
- Go/no-go: 10% Brier improvement; no declaration-to-insured-loss causal assumption; no trading claim without quotes.
- Main risk: Administrative declaration selection, geographic exposure incomplete, policy coverage/reinsurance unknown.
- Negative tests: Zero exposure state, amendment lag, duplicate declaration, severity absent, delisted insurer.

## Capacity, economics and publication
Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $155k; annual operating benefit after direct incremental execution costs $60k; launch delay 7 months; benefit accrued uniformly for 17 months = $85.0k. Net project ROI=(benefit−cost)/cost=-45.2%; half-benefit sensitivity -72.6%; zero benefit −100%. Lever: earnings-risk research value. $60m illustrative insurer risk coverage × 10 bps annual net decision value = $60k; no presumed catastrophic loss avoidance. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.
Difficulty: High. Production feasibility: Medium; exposure and severity data gates. Publication potential: Catastrophe event information and earnings uncertainty; novelty against papers unproven. Archive comparison: Prior municipal insurance withdrawal addressed municipal tax base; this focuses insurer event-level earnings and disclosed exposure, not municipal credit.

## Source ladder
- [FEMA disaster declarations catalog](https://catalog.data.gov/dataset/fema-web-disaster-declarations) — Declaration data are administrative events, not hazard intensity or loss claims; publication lag and amendments matter. (page checked 2026-12-04).
- [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Public submissions and extracted XBRL; filing acceptance/dissemination must be joined to report dates. (page checked 2026-12-04).
Licensed: Licensed insurer catastrophe exposures, reinsurance terms and options history. Permissioned: Approved portfolio positions only if shadowed; no individual insured records. No raw data downloaded or redistribution rights established; official reference links do not imply sufficient granular data.

## Requirements / acceptance
- REQ-01: schema at insurer × state × declaration vintage × reporting period; AC-01: reject unavailable/revised-forward observations and unit mismatches.
- REQ-02: implement Nationwide event count plus trailing loss ratio; AC-02: reconcile synthetic baseline and decision costs, with matched feasible opportunities.
- REQ-03: implement Exposure-weighted hierarchical event classifier; AC-03: reproduce frozen holdout and meet gate: 10% Brier improvement; no declaration-to-insured-loss causal assumption; no trading claim without quotes.
- REQ-04: emit Brier, calibration, tail earnings error, option hedge economics; AC-04: quantify uncertainty, capacity and negative scenarios, not only means.
- NFR-01: deterministic replay with config/data hashes; AC-05: repeat identical synthetic run, check Zero exposure state, amendment lag, duplicate declaration, severity absent, delisted insurer.
- NFR-02: fail closed on unauthorized rights/data and action; AC-06: no restricted data in artifacts and no unapproved actions.

Non-goals: live orders, legal certification, empirical claims from public proxies, or automated production approval.
