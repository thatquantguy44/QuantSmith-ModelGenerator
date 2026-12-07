---
name: cnh-cny-fixing-surprise
description: "Research China RMB Fixing Surprise and Offshore Hedge Basis with point-in-time evidence and falsifiable evaluation."
---
# Skill — B14 — China RMB Fixing Surprise and Offshore Hedge Basis
Trigger: Official fixing and offshore tradable exchange rates may diverge; hedgers need to distinguish a policy signal from ordinary carry.
Prerequisites: source rights, decision clock, approved constraints and schema (official central parity, prior CNY close, basket currencies, CNH/CNY quotes, forward points, holidays).
1. Verify Expectation frozen before fixing; trading decision only after actual publication and executable offshore quote; align local clocks. and archive source/vintage.
2. Generate holiday mismatch, inverted quote sign, revised expectation; record expected negative outcome.
3. Build Prior-close basis and fixed hedge with matched costs; implement Release-aligned residual + error-correction hedge only after baseline gate.
4. Evaluate hedge RMSE, cost-adjusted tracking error, tail loss; stress Fixing formation may change and offshore/onshore access differs; no claim of intervention.; compare Regime-switching state-space with robust hedge bounds only if justified.
5. Stop if ≥10% lower hedge RMSE and no worse 95% ES at same cost; no CNY access assumption is not satisfied. Preserve negative findings.
6. Emit claim ledger, run_manifest, metrics, limitations, reviewer decision. Proposed artifacts only.
Reuse qmg_core temporal, economics and evidence services. No private data or live actions.
