---
name: chile-uf-mortgage-gap
description: "Chile UF Mortgage Indexation Asset-Liability Gap research workflow for Chile bank credit and CLP rates"
---
# Reusable research skill
**QMG-20261218-14 | B — Domestic/global quantitative research | Chile bank credit and CLP rates | draft design, not implemented**

Trigger: Separate indexed mortgage exposures and UF funding mismatch from nominal rates.

1. Read SPEC and source rights; reconstruct bank,quarter,UF asset/liability,announced daily path,NII,curve; use monthly schedule only after publication and filing as-of at decision time.
2. Build synthetic positive and negative fixtures, including NII MAE and stress calibration; unpublished UF schedule test.
3. Run/verify baseline nominal rates and loan growth before candidate indexation-aware distributed lag; compare advanced partial identification with derivatives bounds only if warranted.
4. Freeze splits and costs, test hypothesis: Improve next-quarter bank NII MAE 10% over nominal-rate model.
5. Stress hedges, repricing and accounting detail may be missing; abstain if source missing or identification fails.
6. Emit proposed run_manifest.json, metrics.json, claims.md, review.md and truthful HANDOFF. No executable skill assumed.
