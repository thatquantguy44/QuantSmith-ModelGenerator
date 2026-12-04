# SPEC — Hedge-Fund Financing Concentration Partial-Identification Monitor
QMG-20261204-10 | A — Securities finance | US hedge funds and global dealer financing | Draft v0.1

## Problem and decision
Aggregate leverage and concentration disclosures cannot identify individual bilateral positions, yet point estimates can falsely imply precise stress exposures. Flag periods when aggregate funding vulnerability bounds widen enough to warrant scenario review.

## Falsifiable H1
Distributionally robust aggregate bounds improve coverage of later market stress episodes at equal alert budget versus leverage-only flags.
H0: no incremental out-of-sample decision value versus feasible baseline.

## Mathematics
```text
Given aggregate exposure T and reported concentration bounds, max/min sum_j x_j*z_j subject to x_j>=0, sum x_j=T, concentration and maturity aggregates; z_j stress withdrawal fraction within prespecified scenario bounds; report range, not inferred counterparties.
``

## Data and clock
Grain: public release vintage × aggregate segment × quarter/month. Required: OFR Form PF aggregate leverage/counterparty metrics, SCOOS credit terms, sponsored repo aggregates, stress target. Only monthly/quarterly public release vintage; no bilateral reconstruction or current-position claims. Persist observed_at, published_at, available_at, ingest_at, immutable vintage, source, license, units and timezone; available_at <= decision_at. Missing timestamps block affected evaluation.

## Baseline / model / advanced
- Baseline: Trailing aggregate gross leverage percentile.
- Candidate: Linear/conic partial-identification bounds and stress flag.
- Advanced: Distributionally robust correlated funding scenarios with break detection.
- Evaluation: Stress recall at fixed false alarm rate, bound width, calibration, lead time.
- Go/no-go: 10pp better stress recall at same alert rate over independent holdout episodes or classify inconclusive; no point exposures.
- Main risk: Aggregate definitions change, rare events, mixed frequency and ecological fallacy.
- Negative tests: Two latent allocations with same marginals; wide-bound negative control; missing segment.

## Capacity, economics and publication
Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $130k; annual operating benefit after direct incremental execution costs $55k; launch delay 5 months; benefit accrued uniformly for 19 months = $87.1k. Net project ROI=(benefit−cost)/cost=-33.0%; half-benefit sensitivity -66.5%; zero benefit −100%. Lever: research hours saved. Monitoring efficiency scenario: 8 analysts × 1h/week × 48 weeks × $150 = $57.6k/year ceiling; use $55k annually, no avoided systemic-loss claim. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.
Difficulty: High. Production feasibility: High for public risk monitor; low for individual exposures. Publication potential: Partial identification of nonbank leverage and funding fragility; novelty against papers unproven. Archive comparison: Prior default-fund risk and wrong-way risk were entity-specific loss models; this deliberately bounds what aggregate public financing disclosures can identify.

## Source ladder
- [OFR Hedge Fund Monitor](https://www.financialresearch.gov/hedge-fund-monitor/) — Aggregates Form PF, SCOOS, CFTC and sponsored repo indicators at monthly/quarterly frequencies; not bilateral exposures. (page checked 2026-12-04).
- [Federal Reserve SCOOS](https://www.federalreserve.gov/data/scoos.htm) — Quarterly qualitative financing terms and conditions survey; preserve actual publication dates. (page checked 2026-12-04).
- [September 2026 SCOOS](https://www.federalreserve.gov/data/scoos/scoos-202609.htm) — September survey includes special questions on capital allocation and leverage; survey dates August 11–24; not public until later release. (page checked 2026-12-04).
- [OFR repo data](https://www.financialresearch.gov/short-term-funding-monitor/datasets/repo/) — Daily aggregated repo rate/volume series; cleared typically one day lag, tri-party two days; suppression and publication holidays. (page checked 2026-12-04).
Licensed: Licensed aggregate dealer financing and market stress data. Permissioned: None for public monitoring; approved anonymized aggregates only for internal validation. No raw data downloaded or redistribution rights established; official reference links do not imply sufficient granular data.

## Requirements / acceptance
- REQ-01: schema at public release vintage × aggregate segment × quarter/month; AC-01: reject unavailable/revised-forward observations and unit mismatches.
- REQ-02: implement Trailing aggregate gross leverage percentile; AC-02: reconcile synthetic baseline and decision costs, with matched feasible opportunities.
- REQ-03: implement Linear/conic partial-identification bounds and stress flag; AC-03: reproduce frozen holdout and meet gate: 10pp better stress recall at same alert rate over independent holdout episodes or classify inconclusive; no point exposures.
- REQ-04: emit Stress recall at fixed false alarm rate, bound width, calibration, lead time; AC-04: quantify uncertainty, capacity and negative scenarios, not only means.
- NFR-01: deterministic replay with config/data hashes; AC-05: repeat identical synthetic run, check Two latent allocations with same marginals; wide-bound negative control; missing segment.
- NFR-02: fail closed on unauthorized rights/data and action; AC-06: no restricted data in artifacts and no unapproved actions.

Non-goals: live orders, legal certification, empirical claims from public proxies, or automated production approval.
