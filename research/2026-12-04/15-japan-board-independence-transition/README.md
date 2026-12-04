# Japan Board Independence Transition and Capital Allocation Persistence
**QMG-20261204-15 · B — Domestic/global quant · Japan equities · 93/100 · DESIGN ONLY**

## Problem and decision
Board independence changes may be cosmetic or correlate with real changes in capital deployment; announcement effects alone are insufficient. Identify governance transitions for fundamental research and risk-adjusted cash-flow monitoring.

## Falsifiable H1
Verified board independence transitions improve next-year capex/return-on-capital forecast MAE by 10% versus prior financials alone.
H0: no incremental out-of-sample decision value versus feasible baseline.

## Mathematics
```text
y_i,t+h=alpha_i+lambda_t+sum_k beta_k 1[event_age=k]+gamma'X; y ROIC or capex intensity, event independence threshold change; use staggered cohort-specific comparisons, pretrend test and fixed risk constraints.
``

## Data and clock
Grain: listed company × governance report version × fiscal period. Required: JPX board composition reports, original publication time, ownership, financials, capex, delisting records, local returns. First visible report after nightly update; archive historical versions, never reconstruct from latest-only search; next local session. Persist observed_at, published_at, available_at, ingest_at, immutable vintage, source, license, units and timezone; available_at <= decision_at. Missing timestamps block affected evaluation.

## Baseline / model / advanced
- Baseline: Lagged ROIC and industry medians.
- Candidate: Staggered matched event study with pretrend diagnostics.
- Advanced: Doubly robust cohort-specific treatment effects and selection sensitivity.
- Evaluation: ROIC/capex MAE, pretrends, effect persistence, net overlay.
- Go/no-go: 10% MAE gain and acceptable pretrends; no causal claim under failed overlap or identification.
- Main risk: Reverse causality; company self-selection, translation lag, JPX latest-version search bias.
- Negative tests: Future director disclosure placebo, unchanged boards, delisted companies, translation mismatch.

## Capacity, economics and publication
Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $135k; annual operating benefit after direct incremental execution costs $80k; launch delay 6 months; benefit accrued uniformly for 18 months = $120.0k. Net project ROI=(benefit−cost)/cost=-11.1%; half-benefit sensitivity -55.6%; zero benefit −100%. Lever: capital allocation research value. $100m hypothetical research coverage × 8 bps annual net decision value = $80k; transaction and FX constraints apply. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.
Difficulty: High. Production feasibility: Medium-high subject to archived Japanese reports. Publication potential: Corporate governance and investment policy; novelty against papers unproven. Archive comparison: Prior Japan buyback credibility focused announced repurchase completion; this tests board independence transitions and long-term operating capital allocation.

## Source ladder
- [JPX governance report search](https://www.jpx.co.jp/english/listing/cg-search/index.html) — Nightly updates; search can suppress earlier reports when newer versions exist, so preserve snapshots or historical filings. (page checked 2026-12-04).
- [JPX listed-company search guide](https://www.jpx.co.jp/english/listing/co-search/01.html) — Governance and disclosure history subject to retention; reconstruct delistings and availability. (page checked 2026-12-04).
Licensed: Licensed Japanese financials, corporate action and market return history. Permissioned: None beyond approved research portfolio for shadow decisions. No raw data downloaded or redistribution rights established; official reference links do not imply sufficient granular data.

## Package navigation
[SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md) · [EVALS](EVALS.md)
