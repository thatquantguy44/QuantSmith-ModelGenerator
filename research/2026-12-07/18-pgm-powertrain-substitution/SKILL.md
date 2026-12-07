---
name: pgm-powertrain-substitution
description: "Research South African PGM Powertrain-Mix Demand and Relative Margin with point-in-time evidence and falsifiable evaluation."
---
# Skill — B18 — South African PGM Powertrain-Mix Demand and Relative Margin
Trigger: EV and hybrid adoption affect autocatalyst demand differently; headline total vehicle sales can obscure PGM-specific demand.
Prerequisites: source rights, decision clock, approved constraints and schema (IEA sales by powertrain, USGS supply, loadings ranges, producer volumes/cost, prices and FX).
1. Verify Use only observed historical EV data released at t; projections explicit scenario, never actual; annual report release vintages. and archive source/vintage.
2. Generate EV projection misclassified as realized; zero tailpipe catalyst for BEV but other uses separate; record expected negative outcome.
3. Build Aggregate car sales and trailing PGM prices with matched costs; implement Physical demand accounting with scenario ranges only after baseline gate.
4. Evaluate margin MAE, demand interval coverage, sensitivity; stress Unknown catalyst loadings and recycled supply; metal prices endogenous.; compare Hierarchical substitution elasticity and producer margin model only if justified.
5. Stop if ≥10% lower margin MAE; rank stability across loading bounds; if not, publish scenario only is not satisfied. Preserve negative findings.
6. Emit claim ledger, run_manifest, metrics, limitations, reviewer decision. Proposed artifacts only.
Reuse qmg_core temporal, economics and evidence services. No private data or live actions.
