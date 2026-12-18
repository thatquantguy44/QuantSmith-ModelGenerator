---
name: us-shelter-cohort-filter
description: "US Continuing-Lease Shelter Inflation Cohort Filter research workflow for US inflation and rates"
---
# Reusable research skill
**QMG-20261218-18 | B — Domestic/global quantitative research | US inflation and rates | draft design, not implemented**

Trigger: Model rent reset/sampling lags to improve duration risk estimates.

1. Read SPEC and source rights; reconstruct reference month,first release,CPI rent/OER,proxy vintage; monthly decisions after release; freeze lag weights before holdout at decision time.
2. Build synthetic positive and negative fixtures, including six-month RMSE, coverage; release delay and regime breaks.
3. Run/verify baseline AR(3) and raw new-rent proxy before candidate nonnegative distributed lag; compare advanced latent lease-reset state-space model only if warranted.
4. Freeze splits and costs, test hypothesis: Reduce six-month shelter forecast RMSE 10% versus AR and raw new-rent proxy.
5. Stress new renters not continuing renters; seasonal adjustment revisions; abstain if source missing or identification fails.
6. Emit proposed run_manifest.json, metrics.json, claims.md, review.md and truthful HANDOFF. No executable skill assumed.
