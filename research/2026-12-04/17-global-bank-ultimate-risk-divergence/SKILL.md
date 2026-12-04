---
name: global-bank-ultimate-risk-divergence
description: "Design and evaluate Global Bank Ultimate-Risk Transfer Divergence using point-in-time evidence and independently checked baseline."
---
# Reusable skill
Trigger: research request to adjust country stress concentration using both consolidated risk bases without assuming guarantees are complete.

1. Read SPEC/SOURCES and identify reporting banking system × counterparty country × quarterly vintage; inventory approved BIS consolidated banking series by risk basis, claims categories, reporting breaks, currency, sovereign/financial sector spreads.
2. Enforce BIS public quarterly release only; verify risk-basis series definitions and same universe before comparison. Freeze source versions and release manifest. Missing evidence -> BLOCKED.
3. Create negative fixture Mismatched claim sector, zero denominator, reporting-system change, sign inversion; verify economic and temporal invariants.
4. Build Immediate-counterparty claim share; test against synthetic cost scenario and feasible decisions.
5. Fit Matched series panel with normalized risk-transfer difference on train only; compare Robust hierarchical stress model with coverage and reporting-break bounds only on preregistered validation.
6. Score Country stress rank error, ES scenario sensitivity, coverage on untouched holdout; apply 10% rank-error reduction; no comparison on mismatched universes; report bounds where data missing. Record negative/inconclusive outcomes.
7. Emit claim ledger, run manifest, evaluation report and HANDOFF; independent reviewer verifies numerical artifacts and permissions.

No execution authority or unrestricted data access. Reusable skill is a design document.
