---
name: japan-board-independence-transition
description: "Design and evaluate Japan Board Independence Transition and Capital Allocation Persistence using point-in-time evidence and independently checked baseline."
---
# Reusable skill
Trigger: research request to identify governance transitions for fundamental research and risk-adjusted cash-flow monitoring.

1. Read SPEC/SOURCES and identify listed company × governance report version × fiscal period; inventory approved JPX board composition reports, original publication time, ownership, financials, capex, delisting records, local returns.
2. Enforce First visible report after nightly update; archive historical versions, never reconstruct from latest-only search; next local session. Freeze source versions and release manifest. Missing evidence -> BLOCKED.
3. Create negative fixture Future director disclosure placebo, unchanged boards, delisted companies, translation mismatch; verify economic and temporal invariants.
4. Build Lagged ROIC and industry medians; test against synthetic cost scenario and feasible decisions.
5. Fit Staggered matched event study with pretrend diagnostics on train only; compare Doubly robust cohort-specific treatment effects and selection sensitivity only on preregistered validation.
6. Score ROIC/capex MAE, pretrends, effect persistence, net overlay on untouched holdout; apply 10% MAE gain and acceptable pretrends; no causal claim under failed overlap or identification. Record negative/inconclusive outcomes.
7. Emit claim ledger, run manifest, evaluation report and HANDOFF; independent reviewer verifies numerical artifacts and permissions.

No execution authority or unrestricted data access. Reusable skill is a design document.
