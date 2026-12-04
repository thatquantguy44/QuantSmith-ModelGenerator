---
name: fund-lending-yield-attribution
description: "Design and evaluate Fund Securities-Lending Yield Opportunity Attribution using point-in-time evidence and independently checked baseline."
---
# Reusable skill
Trigger: research request to identify which lending programs merit deeper mandate or execution diligence without ranking managers unfairly.

1. Read SPEC/SOURCES and identify fund series × fiscal year × holding disclosure vintage; inventory approved Fund holdings and NAV, actual reported lending revenue from applicable annual filings, fund type, fee sharing if disclosed, closures.
2. Enforce Annual filing first-public time; holdings snapshots only as publicly available before forecast; validate matching fiscal period and units. Freeze source versions and release manifest. Missing evidence -> BLOCKED.
3. Create negative fixture Delisted funds, zero-report versus missing, fiscal year shift, no-holdings counterfactual; verify economic and temporal invariants.
4. Build Style median lending revenue per NAV; test against synthetic cost scenario and feasible decisions.
5. Fit Hierarchical partial pooling and composition-adjusted residuals on train only; compare Partial identification of lendable fraction with uncertainty decomposition only on preregistered validation.
6. Score Weighted MAE, interval coverage, residual stability, matched-style error on untouched holdout; apply 10% MAE improvement in held-out fund families; no attribution to fee or utilization without actual supporting data. Record negative/inconclusive outcomes.
7. Emit claim ledger, run manifest, evaluation report and HANDOFF; independent reviewer verifies numerical artifacts and permissions.

No execution authority or unrestricted data access. Reusable skill is a design document.
