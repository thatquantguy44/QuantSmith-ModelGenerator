# SPEC — Offshore Corporate Issuance Nationality Misclassification Risk
QMG-20261204-13 | B — Domestic/global quant | Latin America, Asia and developed-market corporate credit | Draft v0.1

## Problem and decision
Residence-based issuance totals can misstate ultimate corporate borrowing when offshore subsidiaries issue international debt. Improve country risk screening by mapping issuer nationality and currency before sovereign/sector credit limits.

## Falsifiable H1
Nationality-adjusted issuance shares improve next-quarter corporate spread-risk forecasts by 10% versus residence aggregates.
H0: no incremental out-of-sample decision value versus feasible baseline.

## Mathematics
```text
gap_c,k=(IDS_nat_c,k-IDS_res_c,k)/max(IDS_nat_c,total,epsilon); k currency, IDS face USD-equivalent with consistent valuation; forecast spread change using lagged gap and controls; no inference of individual hedge.
``

## Data and clock
Grain: country × currency × maturity bucket × vintage quarter. Required: BIS IDS residence/nationality series, maturities, currencies, FX and credit spread proxies, country GDP and rates. Use public BIS vintage release, not reference quarter; next eligible local market decision. Persist observed_at, published_at, available_at, ingest_at, immutable vintage, source, license, units and timezone; available_at <= decision_at. Missing timestamps block affected evaluation.

## Baseline / model / advanced
- Baseline: Residence-only debt ratio and macro controls.
- Candidate: Hierarchical panel local projection using residence-nationality gaps.
- Advanced: Multilevel currency valuation decomposition with robust missing-country shrinkage.
- Evaluation: Spread forecast MAE, rank stability, coverage, hedge-adjusted economic test.
- Go/no-go: 10% out-of-sample MAE improvement and robust results under FX valuation adjustment; no trade without executable spreads.
- Main risk: Nationality is parent domicile not guarantee; FX denomination not unhedged exposure; aggregate face values.
- Negative tests: Offshore conduit scenario, currency valuation shock, zero denominator, no hedge assumption.

## Capacity, economics and publication
Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $160k; annual operating benefit after direct incremental execution costs $120k; launch delay 6 months; benefit accrued uniformly for 18 months = $180.0k. Net project ROI=(benefit−cost)/cost=+12.5%; half-benefit sensitivity -43.8%; zero benefit −100%. Lever: better country credit risk allocation. $150m illustrative credit exposure × 8 bps net annual risk-decision value = $120k; no assumption of access to every market. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.
Difficulty: Medium-high. Production feasibility: High for aggregate dashboard. Publication potential: International corporate funding geography measurement; novelty against papers unproven. Archive comparison: Prior EM external funding fragility used IIP and mismatch; this isolates BIS residence-versus-nationality classification error in corporate bond issuance, not net external balance.

## Source ladder
- [BIS international debt securities](https://data.bis.org/topics/IDS) — Aggregate international debt by residence, issuer nationality, currency and maturity; no holder positions; usage terms apply. (page checked 2026-12-04).
- [BIS bulk data downloads](https://data.bis.org/bulkdownload) — Consolidated and locational banking datasets and debt securities statistics; vintage availability and permitted use require check. (page checked 2026-12-04).
Licensed: Licensed corporate credit spreads, issuer guarantees and curve data. Permissioned: Approved country exposure/risk budget if shadow tested. No raw data downloaded or redistribution rights established; official reference links do not imply sufficient granular data.

## Requirements / acceptance
- REQ-01: schema at country × currency × maturity bucket × vintage quarter; AC-01: reject unavailable/revised-forward observations and unit mismatches.
- REQ-02: implement Residence-only debt ratio and macro controls; AC-02: reconcile synthetic baseline and decision costs, with matched feasible opportunities.
- REQ-03: implement Hierarchical panel local projection using residence-nationality gaps; AC-03: reproduce frozen holdout and meet gate: 10% out-of-sample MAE improvement and robust results under FX valuation adjustment; no trade without executable spreads.
- REQ-04: emit Spread forecast MAE, rank stability, coverage, hedge-adjusted economic test; AC-04: quantify uncertainty, capacity and negative scenarios, not only means.
- NFR-01: deterministic replay with config/data hashes; AC-05: repeat identical synthetic run, check Offshore conduit scenario, currency valuation shock, zero denominator, no hedge assumption.
- NFR-02: fail closed on unauthorized rights/data and action; AC-06: no restricted data in artifacts and no unapproved actions.

Non-goals: live orders, legal certification, empirical claims from public proxies, or automated production approval.
