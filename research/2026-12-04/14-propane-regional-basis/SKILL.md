---
name: propane-regional-basis
description: "Design and evaluate US Regional Propane Inventory Segmentation and Location Basis using point-in-time evidence and independently checked baseline."
---
# Reusable skill
Trigger: research request to size regional price-basis hedges and procurement contingency limits.

1. Read SPEC/SOURCES and identify PADD × weekly release vintage × location quote; inventory approved EIA regional propane stocks, location price quotes, transport proxy, temperature/calendar controls, revised release snapshots.
2. Enforce Use weekly publication timestamp, not week-ending date; hedge after release and quote refresh. Freeze source versions and release manifest. Missing evidence -> BLOCKED.
3. Create negative fixture Swap PADD labels, no-flow bottleneck, publication lag, zero liquidity; verify economic and temporal invariants.
4. Build National stock z-score and seasonal basis; test against synthetic cost scenario and feasible decisions.
5. Fit Location-pair error correction with regional stock shocks on train only; compare Physical flow constrained state-space model with latent bottleneck only on preregistered validation.
6. Score Basis MAE, hedge RMSE, net cost, tail basis risk on untouched holdout; apply 10% lower forecast/hedge error and nonnegative net hedge utility after spreads; block execution without location contracts. Record negative/inconclusive outcomes.
7. Emit claim ledger, run manifest, evaluation report and HANDOFF; independent reviewer verifies numerical artifacts and permissions.

No execution authority or unrestricted data access. Reusable skill is a design document.
