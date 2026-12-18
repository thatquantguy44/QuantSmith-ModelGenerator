---
name: german-order-backlog-coverage
description: "German Unfilled Order Coverage and Industrial Revenue research workflow for Germany/EU industrial equities"
---
# Reusable research skill
**QMG-20261218-12 | B — Domestic/global quantitative research | Germany/EU industrial equities | draft design, not implemented**

Trigger: Estimate backlog conversion rather than assume new orders become revenue.

1. Read SPEC and source rights; reconstruct sector,month,release,backlog,turnover,orders,price adjustment,vintage; join release time to next session; prior issuer exposures at decision time.
2. Build synthetic positive and negative fixtures, including MAE, sector holdout; incompatible units and future revisions.
3. Run/verify baseline lagged orders and production before candidate mixed-frequency distributed lag; compare advanced state-space latent conversion residual only if warranted.
4. Freeze splits and costs, test hypothesis: Improve next-quarter revenue-growth MAE 10% beyond new orders and production.
5. Stress indices not additive; residual is not observed cancellations; abstain if source missing or identification fails.
6. Emit proposed run_manifest.json, metrics.json, claims.md, review.md and truthful HANDOFF. No executable skill assumed.
