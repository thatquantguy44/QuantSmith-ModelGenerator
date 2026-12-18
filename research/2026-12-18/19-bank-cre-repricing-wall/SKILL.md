---
name: bank-cre-repricing-wall
description: "US Bank CRE Repricing versus Maturity Wall research workflow for US regional bank credit"
---
# Reusable research skill
**QMG-20261218-19 | B — Domestic/global quantitative research | US regional bank credit | draft design, not implemented**

Trigger: Separate contractual resets from balloon maturities in CRE stress monitoring.

1. Read SPEC and source rights; reconstruct bank,quarter,release,CRE class,disclosed reset/maturity,delinquency,macro; accepted filing only; failed/merged banks retained at decision time.
2. Build synthetic positive and negative fixtures, including Brier, calibration, tail recall; missing maturities and failed banks.
3. Run/verify baseline CRE/assets and historic delinquency before candidate interval stress features + logistic panel; compare advanced hierarchical competing-risk refinancing only if warranted.
4. Freeze splits and costs, test hypothesis: Improve four-quarter CRE delinquency Brier score 10% versus concentration/lagged delinquency.
5. Stress aggregate Call Reports lack loan terms/NOI; do not infer exact maturity; abstain if source missing or identification fails.
6. Emit proposed run_manifest.json, metrics.json, claims.md, review.md and truthful HANDOFF. No executable skill assumed.
