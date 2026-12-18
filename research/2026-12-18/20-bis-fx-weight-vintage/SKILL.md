---
name: bis-fx-weight-vintage
description: "BIS Effective FX Weight Vintage Import-Cost Exposure research workflow for Multi-country including EM"
---
# Reusable research skill
**QMG-20261218-20 | B — Domestic/global quantitative research | Multi-country including EM | draft design, not implemented**

Trigger: Estimate import-cost FX exposure using predetermined import weights.

1. Read SPEC and source rights; reconstruct country,partner,weight vintage/release,FX,producer price release; prohibit weights based on future trade years; country holdout at decision time.
2. Build synthetic positive and negative fixtures, including RMSE, sign stability, country holdout; future weight and inverted FX tests.
3. Run/verify baseline published NEER + AR before candidate frozen-weight panel distributed lag; compare advanced hierarchical time-varying pass-through with weight uncertainty only if warranted.
4. Freeze splits and costs, test hypothesis: Reduce six-month producer-price RMSE 10% versus broad NEER and lagged inflation.
5. Stress BIS weights reflect competition not importer-specific exposure; archived weights may be missing; abstain if source missing or identification fails.
6. Emit proposed run_manifest.json, metrics.json, claims.md, review.md and truthful HANDOFF. No executable skill assumed.
