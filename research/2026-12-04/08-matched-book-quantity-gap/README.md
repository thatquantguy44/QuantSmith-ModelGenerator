# Matched-Book Security-Specific Quantity Gap Control
**QMG-20261204-08 · A — Securities finance · US equity stock-loan intermediation · 90/100 · DESIGN ONLY**

## Problem and decision
Matched loans and borrows can have uneven share quantities despite matching currency and apparent cash exposure. Choose permitted borrow/return adjustments to limit uncovered security-specific share gaps.

## Falsifiable H1
Quantity-gap control lowers stressed replacement costs by 10% versus threshold rebalancing at equal fill and risk limits.
H0: no incremental out-of-sample decision value versus feasible baseline.

## Mathematics
```text
g_i,t=L_i,t-B_i,t-I_i,t; L shares lent, B borrowed, I eligible owned stock; min_u E[c_i*abs(u_i)+k_i*(g_i-u_i)^+] with u feasible return/borrow adjustments; prohibit negative physical availability and mandate violations.
``

## Data and clock
Grain: security × book × decision timestamp. Required: Shares lent/borrowed, owned eligible supply, contractual return rights, borrow quote sizes, restrictions, event timestamps. After confirmed inventory events, before proposed borrow/return; quotes must be executable at action size. Persist observed_at, published_at, available_at, ingest_at, immutable vintage, source, license, units and timezone; available_at <= decision_at. Missing timestamps block affected evaluation.

## Baseline / model / advanced
- Baseline: Fixed maximum uncovered shares per security.
- Candidate: Convex asymmetric replacement cost inventory controller.
- Advanced: Robust multi-period control with borrow supply scenarios and transaction fees.
- Evaluation: Net replacement cost, uncovered duration, fill rate, tail shortage.
- Go/no-go: 10% reduction in replacement cost; no deterioration in fill beyond 1pp; zero unapproved shortfalls.
- Main risk: Borrow quote selection, hidden owner recalls; shared lots double-counted.
- Negative tests: Zero inventory, borrow termination, quote capacity shock, locked restricted stock.

## Capacity, economics and publication
Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $160k; annual operating benefit after direct incremental execution costs $120k; launch delay 6 months; benefit accrued uniformly for 18 months = $180.0k. Net project ROI=(benefit−cost)/cost=+12.5%; half-benefit sensitivity -43.8%; zero benefit −100%. Lever: avoided replacement and overborrow costs. $300m assumed addressable gross matched-book notional × 4 bps annual net gap saving = $120k; ensure no overlapping inventory benefits. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.
Difficulty: High. Production feasibility: Medium-high with private event history. Publication potential: Inventory control with asymmetric financing costs; novelty against papers unproven. Archive comparison: Prior maturity mismatch tracked cash maturity ladder; this controls share-level directional inventory gap independent of repo tenor.

## Source ladder
- [OFR repo data](https://www.financialresearch.gov/short-term-funding-monitor/datasets/repo/) — Daily aggregated repo rate/volume series; cleared typically one day lag, tri-party two days; suppression and publication holidays. (page checked 2026-12-04).
- [DTCC rules and procedures](https://www.dtcc.com/legal/rules-and-procedures) — Public reference for custody, settlement and clearing rule documents; not an authorization or participant-level event feed. (page checked 2026-12-04).
Licensed: Licensed equity borrow fee and availability market data. Permissioned: Approved book quantities, owner eligibility, borrow quotes. No raw data downloaded or redistribution rights established; official reference links do not imply sufficient granular data.

## Package navigation
[SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md) · [EVALS](EVALS.md)
