# SPEC — 13F Reported Ownership Crowding and Liquidity Exit Sensitivity
QMG-20261204-18 | B — Domestic/global quant | US equity long-only institutional ownership | Draft v0.1

## Problem and decision
Common reported ownership can create correlated potential selling, but 13F cannot reveal current positions or intent. Size liquidity-risk budgets for crowded long holdings after disclosures become public.

## Falsifiable H1
Ownership overlap adjusted for filing staleness improves conditional downside liquidity-risk prediction by 10% over institutional ownership percentage.
H0: no incremental out-of-sample decision value versus feasible baseline.

## Mathematics
```text
O_ij=sum_m min(w_mi,w_mj); weights are manager reported long holdings normalized within reported universe; security crowding C_i=sum_j O_ij*liq_risk_j; forecast spread/impact tail; bound participation <=5% ADV illustrative.
``

## Data and clock
Grain: manager × security × accession × public time. Required: 13F original/amended holdings, CUSIP/issuer, corporate actions, manager reporting relationships, market spreads/ADV and delistings. Actual accession dissemination; quarter-end holdings not immediately public; no inferred current shorts; freeze latest available report. Persist observed_at, published_at, available_at, ingest_at, immutable vintage, source, license, units and timezone; available_at <= decision_at. Missing timestamps block affected evaluation.

## Baseline / model / advanced
- Baseline: Institutional ownership share and ADV.
- Candidate: Sparse overlap graph with stale-vintage confidence weights.
- Advanced: Dynamic low-rank ownership overlap and stress propagation bounds.
- Evaluation: Tail loss pinball, market impact prediction, calibration, capacity.
- Go/no-go: 10% lower tail pinball loss after lag controls; no causal forced-sale claim; net risk utility nonnegative.
- Main risk: 13F missing shorts, derivatives and nonreporting institutions; double-counted managers, corporate actions.
- Negative tests: Same gross ownership different overlap, confidential omission, stale amendment, delisted issue.

## Capacity, economics and publication
Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $120k; annual operating benefit after direct incremental execution costs $80k; launch delay 4 months; benefit accrued uniformly for 20 months = $133.3k. Net project ROI=(benefit−cost)/cost=+11.1%; half-benefit sensitivity -44.4%; zero benefit −100%. Lever: liquidity risk and execution planning. $100m illustrative monitored equity book × 8 bps annual avoided impact = $80k; no assumption of realizable sales from old holdings. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.
Difficulty: Medium-high. Production feasibility: High public graph; execution needs quotes. Publication potential: Institutional ownership networks and liquidity risk; novelty against papers unproven. Archive comparison: Prior CFTC positioning concentration was futures categories; this uses delayed manager long equity ownership overlap, not a securities loan supply model.

## Source ladder
- [SEC 13F flat files](https://www.sec.gov/data-research/sec-markets-data/form-13f-data-sets) — Public as-filed reported holdings; cannot observe shorts, intraquarter trades or complete portfolios. (page checked 2026-12-04).
- [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Public submissions and extracted XBRL; filing acceptance/dissemination must be joined to report dates. (page checked 2026-12-04).
Licensed: Licensed market depth, price history, survivorship-free securities mapping. Permissioned: Approved portfolio positions for shadow risk only. No raw data downloaded or redistribution rights established; official reference links do not imply sufficient granular data.

## Requirements / acceptance
- REQ-01: schema at manager × security × accession × public time; AC-01: reject unavailable/revised-forward observations and unit mismatches.
- REQ-02: implement Institutional ownership share and ADV; AC-02: reconcile synthetic baseline and decision costs, with matched feasible opportunities.
- REQ-03: implement Sparse overlap graph with stale-vintage confidence weights; AC-03: reproduce frozen holdout and meet gate: 10% lower tail pinball loss after lag controls; no causal forced-sale claim; net risk utility nonnegative.
- REQ-04: emit Tail loss pinball, market impact prediction, calibration, capacity; AC-04: quantify uncertainty, capacity and negative scenarios, not only means.
- NFR-01: deterministic replay with config/data hashes; AC-05: repeat identical synthetic run, check Same gross ownership different overlap, confidential omission, stale amendment, delisted issue.
- NFR-02: fail closed on unauthorized rights/data and action; AC-06: no restricted data in artifacts and no unapproved actions.

Non-goals: live orders, legal certification, empirical claims from public proxies, or automated production approval.
