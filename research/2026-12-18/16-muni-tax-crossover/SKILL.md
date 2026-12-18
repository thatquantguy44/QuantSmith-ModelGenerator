---
name: muni-tax-crossover
description: "Municipal Tax-Equivalent Crossover Curve research workflow for US munis/Treasuries"
---
# Reusable research skill
**QMG-20261218-16 | B — Domestic/global quantitative research | US munis/Treasuries | draft design, not implemented**

Trigger: Estimate mandate-specific tax-adjusted relative value with credit/call/liquidity controls.

1. Read SPEC and source rights; reconstruct CUSIP,trade time,yield convention,call schedule,tax status,curve,bid/ask; known terms and quotes only; no future corrections at decision time.
2. Build synthetic positive and negative fixtures, including net yield error, tracking risk, turnover; AMT/taxable munis and call fixtures.
3. Run/verify baseline nominal muni/Treasury ratio before candidate matched key-rate/call-adjusted curve; compare advanced robust after-tax utility optimization only if warranted.
4. Freeze splits and costs, test hypothesis: Reduce cost-adjusted relative-value forecast error 10% vs nominal ratio.
5. Stress tax rates heterogeneous; public trades not executable quotes; abstain if source missing or identification fails.
6. Emit proposed run_manifest.json, metrics.json, claims.md, review.md and truthful HANDOFF. No executable skill assumed.
