# Bilateral Repo Default Closeout Valuation Dispersion
**QMG-20261204-06 · A — Securities finance · US/European bilateral repo · 92/100 · DESIGN ONLY**

## Problem and decision
Closeout prices can depend on quote size, availability and timing in stressed markets; a single mid quote may understate valuation uncertainty. Provide an independently reviewed range for contractual closeout amounts and valuation evidence.

## Falsifiable H1
Size-aware executable valuation intervals reduce stressed liquidation pricing error by 15% versus mid marks and retain nominal 90% coverage.
H0: no incremental out-of-sample decision value versus feasible baseline.

## Mathematics
```text
V = sum_i q_i*p_i - cost_i(q_i); q signed quantities, p executable price at valid time and size, cost contractual transaction costs; optimize lower/upper V over authorized quote/valuation set; net only legally valid agreement scope.
``

## Data and clock
Grain: agreement × security × quote timestamp × executable size. Required: Contract version and base currency, positions, quote sizes, timestamps, fills, costs and notice/valuation windows. Freeze contract and information available at authorized valuation time; later fills separate validation labels. Persist observed_at, published_at, available_at, ingest_at, immutable vintage, source, license, units and timezone; available_at <= decision_at. Missing timestamps block affected evaluation.

## Baseline / model / advanced
- Baseline: Last available midpoint with standard spread.
- Candidate: Size-stratified quote interval and constrained signed valuation.
- Advanced: Robust liquidation schedule with liquidity impact and price uncertainty.
- Evaluation: Absolute pricing error, interval coverage, audit evidence completeness.
- Go/no-go: 15% lower error and 85–95% empirical coverage on independent episodes; zero unsupported legal valuations.
- Main risk: Defaults rare; stressed trade sample selection; hypothetical bids not executable; legal terms differ.
- Negative tests: Crossed/stale bids, missing agreement scope, sign reversal, invalid quote size, no market case.

## Capacity, economics and publication
Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $175k; annual operating benefit after direct incremental execution costs $100k; launch delay 7 months; benefit accrued uniformly for 17 months = $141.7k. Net project ROI=(benefit−cost)/cost=-19.0%; half-benefit sensitivity -59.5%; zero benefit −100%. Lever: review efficiency; no assumed trading alpha. Assume 400 independently reviewed valuation cases/year × $250 saved review cost = $100k/year; exclude unobserved default loss gains. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.
Difficulty: High. Production feasibility: Medium pending quote and contract access. Publication potential: Microstructure of stressed closeout valuation; novelty against papers unproven. Archive comparison: Prior wrong-way risk estimated joint default loss; here the decision is valuation evidence conditional on default or rehearsal, not default probability.

## Source ladder
- [ICMA repo default FAQ](https://www.icmagroup.org/market-practice-and-regulatory-policy/repo-and-collateral-markets/icma-ercc-publications/frequently-asked-questions-on-repo/26-what-happens-to-repo-in-a-default/) — Describes default valuation choices and netting under GMRA versions; actual contracts and legal review control. (page checked 2026-12-04).
- [DTCC rules and procedures](https://www.dtcc.com/legal/rules-and-procedures) — Public reference for custody, settlement and clearing rule documents; not an authorization or participant-level event feed. (page checked 2026-12-04).
Licensed: Licensed executable bond/dealer quotes, liquidity and FX histories. Permissioned: Authorized contracts, positions, independent valuation and default/closeout records. No raw data downloaded or redistribution rights established; official reference links do not imply sufficient granular data.

## Package navigation
[SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md) · [EVALS](EVALS.md)
