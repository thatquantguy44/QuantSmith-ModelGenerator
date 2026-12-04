# US Inventory-Sales Disagreement and Earnings Margin Compression
**QMG-20261204-12 · B — Domestic/global quant · US manufacturing, wholesale and retail equities · 96/100 · DESIGN ONLY**

## Problem and decision
Inventory build may signal unsold goods or intentional restocking; sales-adjusted sector data can help distinguish them. Adjust forward earnings margin estimates and flag excess inventory exposure.

## Falsifiable H1
Inventory-to-sales innovation conditional on gross margin and sector composition improves next-quarter margin MAE by 10% over lagged margins.
H0: no incremental out-of-sample decision value versus feasible baseline.

## Mathematics
```text
I_s=delta log(inventory_s/sales_s)-seasonal_expected_s; margin_i,t+1=alpha_i+beta I_s+gamma lagged margin_i+controls; weights fixed at prior sector membership; use nominal deflator sensitivity.
``

## Data and clock
Grain: sector × release month × issuer reporting quarter. Required: Census inventories/sales, QFR financial tables, SEC filing revenue/cost of sales, sector mapping, earnings timestamps. First release date only; September MTIS released November 17; never map quarter-end to availability; issuer fundamentals before decision. Persist observed_at, published_at, available_at, ingest_at, immutable vintage, source, license, units and timezone; available_at <= decision_at. Missing timestamps block affected evaluation.

## Baseline / model / advanced
- Baseline: Trailing issuer gross margin and sector growth.
- Candidate: Mixed-frequency panel regression with sector random effects.
- Advanced: State-space restocking vs involuntary inventory decomposition.
- Evaluation: Margin MAE, directional accuracy, calibration, cost-adjusted overlay.
- Go/no-go: 10% holdout MAE improvement and sign stability across demand regimes; no lookahead.
- Main risk: Nominal price inflation, compositional changes, current-vintage revisions.
- Negative tests: Use placebo future release, inflation shock, delisted issuer, missing COGS.

## Capacity, economics and publication
Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $115k; annual operating benefit after direct incremental execution costs $100k; launch delay 4 months; benefit accrued uniformly for 20 months = $166.7k. Net project ROI=(benefit−cost)/cost=+44.9%; half-benefit sensitivity -27.5%; zero benefit −100%. Lever: earnings-risk decision value. $100m assumed monitored book × 10 bps annual net margin-risk decision value = $100k; turnover and liquidity must be independently costed. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.
Difficulty: Medium. Production feasibility: Very high for public research prototype. Publication potential: Business-cycle inventory and corporate margin transmission; novelty against papers unproven. Archive comparison: Prior XBRL cash conversion was issuer accounting/restatement lineage; this is released aggregate inventory-vs-sales and forward margin dynamics.

## Source ladder
- [Census manufacturing and trade inventories/sales](https://www.census.gov/mtis/current/index.html) — November 17 release reports September activity; monthly nominal sales and inventories, not real quantities. (page checked 2026-12-04).
- [Census historical QFR tables](https://www.census.gov/econ/qfr/hist_financial.html) — Quarterly sector financial statements, historical publication tables. (page checked 2026-12-04).
- [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Public submissions and extracted XBRL; filing acceptance/dissemination must be joined to report dates. (page checked 2026-12-04).
Licensed: Licensed point-in-time sector memberships, consensus earnings and prices. Permissioned: Authorized portfolio and risk attribution only for deployment. No raw data downloaded or redistribution rights established; official reference links do not imply sufficient granular data.

## Package navigation
[SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md) · [EVALS](EVALS.md)
