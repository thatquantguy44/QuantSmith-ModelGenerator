# PLAN — Cross-Border Fertilizer Cost Shock and Crop Input Margin
Design only. Market: Brazil, India and US agricultural commodity/equity exposures.

**Pipeline:** Capture World Bank fertilizer and crop price series, historical crop input coefficients, harvest/yield, FX, local basis and transport costs; normalize to crop × country × season × release vintage; apply clock policy: Monthly public price vintage after release; pre-season nutrient weights; annual USDA values not current foreign application rates. Preserve release manifests, source version and rights. Use source-specific explicit unknown values rather than zero-filling.

**Baseline and candidate:** Build Crop-price-only margin proxy before Structural input-output margin scenario with lagged procurement. Keep feature construction and available opportunity sets identical; advanced alternative Bayesian hierarchical pass-through and stochastic input substitution only after baseline comparison. Decision output: Quantify fertilizer-sensitive crop margins and hedge input/output exposure jointly.

**Implementation interfaces:** `adapters/fertilizer_crop_input_margin.py` → `schemas.py` (grain/units/time) → `baseline.py` → `model.py` → `policy.py` (constraints from SPEC) → `eval.py`. Each interface receives immutable as_of and config; no direct source retrieval during holdout scoring. Shared temporal joins, evidence and cost modules reuse across ideas.

**Risk-specific design:** World Bank benchmark differs from farmgate cost; annual weights, subsidies and currency distort pass-through. Require negative fixtures: Zero fertilizer exposure, outdated price survey rejected, exchange conversion, yield drought. Holdout metric Margin MAE, hedge ES, sensitivity to input price, FX and yield; gate 10% improvement with pre-season data; zero invented foreign nutrient quantities; no trading claim absent executable inputs. Route missing evidence to BLOCKED, preserve failed runs.

**Cost and capacity:** $40m illustrative agricultural exposure × 20 bps annual net decision benefit = $80k; local contracts and liquidity must be verified. Independent economic signoff required. Medium; local coefficients are a key blocker.
