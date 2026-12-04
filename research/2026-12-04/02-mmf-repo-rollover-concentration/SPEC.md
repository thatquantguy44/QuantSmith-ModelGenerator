# SPEC — Money-Fund Repo Counterparty Rollover Concentration
QMG-20261204-02 | A — Securities finance | US money-market funding | Draft v0.1

## Problem and decision
Aggregate repo maturity hides dependence on a small set of cash-investor fund families whose reinvestment may be correlated. Diversify funding sources and prearrange replacement capacity before concentrated external maturities.

## Falsifiable H1
A concentration-adjusted maturity score improves next-report-period funding contraction prediction by 10% over maturity buckets alone.
H0: no incremental out-of-sample decision value versus feasible baseline.

## Mathematics
```text
H_d = sum_g (M_gd/M_d)^2; M_gd is cash supplied by fund family g maturing in bucket d; risk score S_d=M_d*H_d; stress replacement cash <= independently available credit capacity.
``

## Data and clock
Grain: fund series × repo counterparty × disclosed maturity bucket × filing vintage. Required: N-MFP repo holdings, fund family, reported counterparty, maturity, collateral category, fund assets and release timestamp. Use first public accession or later bulk download timestamp; monthly planning only, no real-time rollover prediction. Persist observed_at, published_at, available_at, ingest_at, immutable vintage, source, license, units and timezone; available_at <= decision_at. Missing timestamps block affected evaluation.

## Baseline / model / advanced
- Baseline: Total maturing reported repo dollars by bucket.
- Candidate: Family-clustered rollover regression plus concentration stress.
- Advanced: Hierarchical correlated withdrawal simulator with robust bounds for unidentified affiliations.
- Evaluation: Contraction forecast MAE, concentration, replacement liquidity cost, coverage.
- Go/no-go: 10% MAE improvement; 90% nominal stress interval coverage checked; no unsupported fund-level renewal prediction.
- Main risk: Sparse snapshots omit intervening trades; fund family links imperfect; repo amounts may be reported at different granularity.
- Negative tests: Treat missing family as unknown; simulate same gross maturity with two different concentrations; remove overlapping funds.

## Capacity, economics and publication
Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $180k; annual operating benefit after direct incremental execution costs $200k; launch delay 6 months; benefit accrued uniformly for 18 months = $300.0k. Net project ROI=(benefit−cost)/cost=+66.7%; half-benefit sensitivity -16.7%; zero benefit −100%. Lever: avoided replacement premiums. $1bn assumed funding × 2 bps annual avoidable replacement premium = $200k; only feasible substitute capacity counts. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.
Difficulty: Medium-high. Production feasibility: High for aggregate dashboard; private validation for actions. Publication potential: Funding network concentration and rollover risk; novelty against papers unproven. Archive comparison: Prior repo maturity survival modeled own book mismatches; this models external money-fund investor concentration and rollover correlation.

## Source ladder
- [SEC N-MFP flat files](https://www.sec.gov/data-research/sec-markets-data/dera-form-n-mfp-data-sets) — Monthly money-market fund filings, as filed; quarterly or daily investor flows not implied by these holdings. (page checked 2026-12-04).
- [GLEIF concatenated files](https://www.gleif.org/en/lei-data/gleif-concatenated-file/download-the-concatenated-file) — Level 1, Level 2 and reporting-exception files; accounting parent links are not proof of legal guarantees or netting rights. (page checked 2026-12-04).
- [OFR repo data](https://www.financialresearch.gov/short-term-funding-monitor/datasets/repo/) — Daily aggregated repo rate/volume series; cleared typically one day lag, tri-party two days; suppression and publication holidays. (page checked 2026-12-04).
Licensed: Licensed fund flow and bilateral repo market data. Permissioned: Approved funding counterparty maturity and renewal logs. No raw data downloaded or redistribution rights established; official reference links do not imply sufficient granular data.

## Requirements / acceptance
- REQ-01: schema at fund series × repo counterparty × disclosed maturity bucket × filing vintage; AC-01: reject unavailable/revised-forward observations and unit mismatches.
- REQ-02: implement Total maturing reported repo dollars by bucket; AC-02: reconcile synthetic baseline and decision costs, with matched feasible opportunities.
- REQ-03: implement Family-clustered rollover regression plus concentration stress; AC-03: reproduce frozen holdout and meet gate: 10% MAE improvement; 90% nominal stress interval coverage checked; no unsupported fund-level renewal prediction.
- REQ-04: emit Contraction forecast MAE, concentration, replacement liquidity cost, coverage; AC-04: quantify uncertainty, capacity and negative scenarios, not only means.
- NFR-01: deterministic replay with config/data hashes; AC-05: repeat identical synthetic run, check Treat missing family as unknown; simulate same gross maturity with two different concentrations; remove overlapping funds.
- NFR-02: fail closed on unauthorized rights/data and action; AC-06: no restricted data in artifacts and no unapproved actions.

Non-goals: live orders, legal certification, empirical claims from public proxies, or automated production approval.
