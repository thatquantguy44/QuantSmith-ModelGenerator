---
name: index-reconstitution-borrow-imbalance
description: "Design and evaluate Index Reconstitution Borrow-Imbalance Event Study using point-in-time evidence and independently checked baseline."
---
# Reusable skill
Trigger: research request to reserve or release lendable shares around announced membership changes.

1. Read SPEC/SOURCES and identify security × announcement vintage × session; inventory approved Membership list vintage, old/new weights, historical float, shares on loan, available shares, fee, eligible locate requests, prices.
2. Enforce At 08:00 ET use previous disseminated membership lists and prior-close loan snapshots; December 4 evening update unavailable this morning; decision before market open. Freeze source versions and release manifest. Missing evidence -> BLOCKED.
3. Create negative fixture Placebo announcements; reverse signed flow; exclude final-list edits from earlier runs; verify economic and temporal invariants.
4. Build Trailing 20-session utilization by security; test against synthetic cost scenario and feasible decisions.
5. Fit Local matched event panel with signed flow proxy and pretrend tests on train only; compare Regression discontinuity near index thresholds with heterogeneous effects and uncertainty-aware reservation only on preregistered validation.
6. Score MAE, utilization calibration, eligible fill rate, net fee opportunity cost on untouched holdout; apply 10% lower MAE on held-out reconstitutions and noninferior eligible fill rate; zero inventory violations. Record negative/inconclusive outcomes.
7. Emit claim ledger, run manifest, evaluation report and HANDOFF; independent reviewer verifies numerical artifacts and permissions.

No execution authority or unrestricted data access. Reusable skill is a design document.
