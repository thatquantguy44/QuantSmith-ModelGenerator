---
name: fertilizer-crop-input-margin
description: "Design and evaluate Cross-Border Fertilizer Cost Shock and Crop Input Margin using point-in-time evidence and independently checked baseline."
---
# Reusable skill
Trigger: research request to quantify fertilizer-sensitive crop margins and hedge input/output exposure jointly.

1. Read SPEC/SOURCES and identify crop × country × season × release vintage; inventory approved World Bank fertilizer and crop price series, historical crop input coefficients, harvest/yield, FX, local basis and transport costs.
2. Enforce Monthly public price vintage after release; pre-season nutrient weights; annual USDA values not current foreign application rates. Freeze source versions and release manifest. Missing evidence -> BLOCKED.
3. Create negative fixture Zero fertilizer exposure, outdated price survey rejected, exchange conversion, yield drought; verify economic and temporal invariants.
4. Build Crop-price-only margin proxy; test against synthetic cost scenario and feasible decisions.
5. Fit Structural input-output margin scenario with lagged procurement on train only; compare Bayesian hierarchical pass-through and stochastic input substitution only on preregistered validation.
6. Score Margin MAE, hedge ES, sensitivity to input price, FX and yield on untouched holdout; apply 10% improvement with pre-season data; zero invented foreign nutrient quantities; no trading claim absent executable inputs. Record negative/inconclusive outcomes.
7. Emit claim ledger, run manifest, evaluation report and HANDOFF; independent reviewer verifies numerical artifacts and permissions.

No execution authority or unrestricted data access. Reusable skill is a design document.
