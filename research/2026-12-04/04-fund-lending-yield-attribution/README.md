# Fund Securities-Lending Yield Opportunity Attribution
**QMG-20261204-04 · A — Securities finance · US registered funds · 94/100 · DESIGN ONLY**

## Problem and decision
Fund lending revenue relative to assets confounds mandate, portfolio composition, availability and realized securities-loan pricing. Identify which lending programs merit deeper mandate or execution diligence without ranking managers unfairly.

## Falsifiable H1
A composition-adjusted public-fund model reduces out-of-sample annual revenue prediction error by 10% versus AUM-only and produces stable unexplained residuals.
H0: no incremental out-of-sample decision value versus feasible baseline.

## Mathematics
```text
y_f=annual net lending income_f/average NAV_f; yhat_f=alpha_style+sum_i w_fi*beta_bucket(i)+gamma'Z_f; w are disclosed holdings weights, Z reporting covariates; unknown lendability is bounded, not imputed as zero.
``

## Data and clock
Grain: fund series × fiscal year × holding disclosure vintage. Required: Fund holdings and NAV, actual reported lending revenue from applicable annual filings, fund type, fee sharing if disclosed, closures. Annual filing first-public time; holdings snapshots only as publicly available before forecast; validate matching fiscal period and units. Persist observed_at, published_at, available_at, ingest_at, immutable vintage, source, license, units and timezone; available_at <= decision_at. Missing timestamps block affected evaluation.

## Baseline / model / advanced
- Baseline: Style median lending revenue per NAV.
- Candidate: Hierarchical partial pooling and composition-adjusted residuals.
- Advanced: Partial identification of lendable fraction with uncertainty decomposition.
- Evaluation: Weighted MAE, interval coverage, residual stability, matched-style error.
- Go/no-go: 10% MAE improvement in held-out fund families; no attribution to fee or utilization without actual supporting data.
- Main risk: Unobserved restrictions and revenue conventions; N-CEN schema gap; reporting selection and survivorship.
- Negative tests: Delisted funds, zero-report versus missing, fiscal year shift, no-holdings counterfactual.

## Capacity, economics and publication
Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $125k; annual operating benefit after direct incremental execution costs $100k; launch delay 5 months; benefit accrued uniformly for 19 months = $158.3k. Net project ROI=(benefit−cost)/cost=+26.7%; half-benefit sensitivity -36.7%; zero benefit −100%. Lever: verified incremental net lending income. Assume $250m confirmed addressable assets × 4 bps annual incremental net fee = $100k; public residuals alone cannot justify this realization. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.
Difficulty: Medium. Production feasibility: High for exploratory benchmark; conditional for recommendations. Publication potential: Public fund disclosure and lending economics; novelty against papers unproven. Archive comparison: Prior beneficial-owner revenue-sharing optimized contracts and selection bias corrected observed fees; this estimates peer fund-level attribution and uncertainty from public filings.

## Source ladder
- [SEC N-PORT flat files](https://www.sec.gov/data-research/sec-markets-data/form-n-port-data-sets) — Publicly disseminated portfolio filings in quarterly bulk packages; no daily lendable inventory. (page checked 2026-12-04).
- [SEC N-CEN flat files](https://www.sec.gov/data-research/sec-markets-data/form-n-cen-data-sets) — Annual fund reports in quarterly downloads; SEC notes a schema 3.1 coverage gap on this page. (page checked 2026-12-04).
- [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Public submissions and extracted XBRL; filing acceptance/dissemination must be joined to report dates. (page checked 2026-12-04).
Licensed: Licensed fee/utilization market panel and fund classifications. Permissioned: Owner-authorized lendability, fees and split detail for adjudication. No raw data downloaded or redistribution rights established; official reference links do not imply sufficient granular data.

## Package navigation
[SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md) · [EVALS](EVALS.md)
