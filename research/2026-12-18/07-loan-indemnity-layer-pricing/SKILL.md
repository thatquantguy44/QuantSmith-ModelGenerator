---
name: loan-indemnity-layer-pricing
description: "Securities Loan Indemnity Deductible Attachment research workflow for US agency lending"
---
# Reusable research skill
**QMG-20261218-07 | A — Securities finance | US agency lending | draft design, not implemented**

Trigger: Estimate contract-specific contingent indemnity layers.

1. Read SPEC and source rights; reconstruct coverage ID, exclusions, limits, loss definition, collateral closeout; known approved scope before quote; realized loss labels later at decision time.
2. Build synthetic positive and negative fixtures, including payout exactness, stress MAE; exclusions and exhausted aggregate limit.
3. Run/verify baseline proportional notional cost before candidate payout waterfall Monte Carlo; compare advanced robust tail allocation with sparse-loss bounds only if warranted.
4. Freeze splits and costs, test hypothesis: Improve stress-cost MAE 10% over proportional allocation and reproduce fixture payouts exactly.
5. Stress deductibles are hypothetical contract terms, not universal market features; abstain if source missing or identification fails.
6. Emit proposed run_manifest.json, metrics.json, claims.md, review.md and truthful HANDOFF. No executable skill assumed.
