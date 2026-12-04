---
name: repo-closeout-valuation-dispersion
description: "Design and evaluate Bilateral Repo Default Closeout Valuation Dispersion using point-in-time evidence and independently checked baseline."
---
# Reusable skill
Trigger: research request to provide an independently reviewed range for contractual closeout amounts and valuation evidence.

1. Read SPEC/SOURCES and identify agreement × security × quote timestamp × executable size; inventory approved Contract version and base currency, positions, quote sizes, timestamps, fills, costs and notice/valuation windows.
2. Enforce Freeze contract and information available at authorized valuation time; later fills separate validation labels. Freeze source versions and release manifest. Missing evidence -> BLOCKED.
3. Create negative fixture Crossed/stale bids, missing agreement scope, sign reversal, invalid quote size, no market case; verify economic and temporal invariants.
4. Build Last available midpoint with standard spread; test against synthetic cost scenario and feasible decisions.
5. Fit Size-stratified quote interval and constrained signed valuation on train only; compare Robust liquidation schedule with liquidity impact and price uncertainty only on preregistered validation.
6. Score Absolute pricing error, interval coverage, audit evidence completeness on untouched holdout; apply 15% lower error and 85–95% empirical coverage on independent episodes; zero unsupported legal valuations. Record negative/inconclusive outcomes.
7. Emit claim ledger, run manifest, evaluation report and HANDOFF; independent reviewer verifies numerical artifacts and permissions.

No execution authority or unrestricted data access. Reusable skill is a design document.
