# SPEC — Global Bank Ultimate-Risk Transfer Divergence
QMG-20261204-17 | B — Domestic/global quant | Global banking claims, emerging and developed market credit | Draft v0.1

## Problem and decision
Immediate-counterparty geography can differ from ultimate-risk geography, obscuring how guarantees transfer banking exposure. Adjust country stress concentration using both consolidated risk bases without assuming guarantees are complete.

## Falsifiable H1
Ultimate-risk versus immediate-counterparty differences improve out-of-sample country stress loss ranking by 10% over immediate claims alone.
H0: no incremental out-of-sample decision value versus feasible baseline.

## Mathematics
```text
D_c=(U_c-I_c)/max(I_c,epsilon); U and I are comparable consolidated claims on ultimate and immediate risk bases; compute stressed exposure U_c*s_c with country loss scenario s_c; cap allocations, do not treat aggregates as bank positions.
``

## Data and clock
Grain: reporting banking system × counterparty country × quarterly vintage. Required: BIS consolidated banking series by risk basis, claims categories, reporting breaks, currency, sovereign/financial sector spreads. BIS public quarterly release only; verify risk-basis series definitions and same universe before comparison. Persist observed_at, published_at, available_at, ingest_at, immutable vintage, source, license, units and timezone; available_at <= decision_at. Missing timestamps block affected evaluation.

## Baseline / model / advanced
- Baseline: Immediate-counterparty claim share.
- Candidate: Matched series panel with normalized risk-transfer difference.
- Advanced: Robust hierarchical stress model with coverage and reporting-break bounds.
- Evaluation: Country stress rank error, ES scenario sensitivity, coverage.
- Go/no-go: 10% rank-error reduction; no comparison on mismatched universes; report bounds where data missing.
- Main risk: Aggregate reporting breaks, guarantees incomplete, nationality vs residence confusion.
- Negative tests: Mismatched claim sector, zero denominator, reporting-system change, sign inversion.

## Capacity, economics and publication
Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $140k; annual operating benefit after direct incremental execution costs $90k; launch delay 5 months; benefit accrued uniformly for 19 months = $142.5k. Net project ROI=(benefit−cost)/cost=+1.8%; half-benefit sensitivity -49.1%; zero benefit −100%. Lever: risk screening improvement. $150m assumed country risk coverage × 6 bps annual net decision benefit = $90k; no systemic-loss attribution. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.
Difficulty: High. Production feasibility: Medium-high pending comparable risk-basis coverage. Publication potential: International banking risk measurement; novelty against papers unproven. Archive comparison: Prior EM IIP fragility modeled external balance; this evaluates bank risk-transfer geography across consolidated claims, distinct from sovereign funding and corporate IDS issuance.

## Source ladder
- [BIS bulk data downloads](https://data.bis.org/bulkdownload) — Consolidated and locational banking datasets and debt securities statistics; vintage availability and permitted use require check. (page checked 2026-12-04).
- [BIS international debt securities](https://data.bis.org/topics/IDS) — Aggregate international debt by residence, issuer nationality, currency and maturity; no holder positions; usage terms apply. (page checked 2026-12-04).
Licensed: Licensed country/bank credit market spreads and issuer mapping. Permissioned: Authorized country risk limits for shadow use; no client-level attribution. No raw data downloaded or redistribution rights established; official reference links do not imply sufficient granular data.

## Requirements / acceptance
- REQ-01: schema at reporting banking system × counterparty country × quarterly vintage; AC-01: reject unavailable/revised-forward observations and unit mismatches.
- REQ-02: implement Immediate-counterparty claim share; AC-02: reconcile synthetic baseline and decision costs, with matched feasible opportunities.
- REQ-03: implement Matched series panel with normalized risk-transfer difference; AC-03: reproduce frozen holdout and meet gate: 10% rank-error reduction; no comparison on mismatched universes; report bounds where data missing.
- REQ-04: emit Country stress rank error, ES scenario sensitivity, coverage; AC-04: quantify uncertainty, capacity and negative scenarios, not only means.
- NFR-01: deterministic replay with config/data hashes; AC-05: repeat identical synthetic run, check Mismatched claim sector, zero denominator, reporting-system change, sign inversion.
- NFR-02: fail closed on unauthorized rights/data and action; AC-06: no restricted data in artifacts and no unapproved actions.

Non-goals: live orders, legal certification, empirical claims from public proxies, or automated production approval.
