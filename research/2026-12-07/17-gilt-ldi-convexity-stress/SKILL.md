---
name: gilt-ldi-convexity-stress
description: "Research UK Gilt LDI Nonlinear Duration-Liquidity Feedback with point-in-time evidence and falsifiable evaluation."
---
# Skill — B17 — UK Gilt LDI Nonlinear Duration-Liquidity Feedback
Trigger: A linear DV01 stress ignores nonlinear forced selling when derivative margin drains pension liquidity.
Prerequisites: source rights, decision clock, approved constraints and schema (nominal/real gilt curves, swap DV01 proxies, stress buffer scenarios, market depth and historical liquidity).
1. Verify BoE curves only after published following-day update; no use of same-day future public curve; stress scenarios use as-of exposures. and archive source/vintage.
2. Generate negative cash, illiquid sale cap, nonconvergent feedback; record expected negative outcome.
3. Build Linear duration shock with fixed liquidity cost with matched costs; implement Piecewise threshold feedback simulation only after baseline gate.
4. Evaluate tail exceedance calibration, stress yield error, sensitivity; stress Public curves do not reveal actual LDI leverage; microdata access required to validate causality.; compare Heterogeneous agent fixed point with endogenous market depth only if justified.
5. Stop if ≥10% lower holdout stress quantile loss; no calibration exclusively on 2022; bounded results under shocks is not satisfied. Preserve negative findings.
6. Emit claim ledger, run_manifest, metrics, limitations, reviewer decision. Proposed artifacts only.
Reuse qmg_core temporal, economics and evidence services. No private data or live actions.
