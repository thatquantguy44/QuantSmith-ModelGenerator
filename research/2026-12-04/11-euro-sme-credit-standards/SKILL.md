---
name: euro-sme-credit-standards
description: "Design and evaluate Euro-Area Bank Lending Standards and SME Equity Credit Sensitivity using point-in-time evidence and independently checked baseline."
---
# Reusable skill
Trigger: research request to adjust country/sector risk budgets for firms dependent on bank credit.

1. Read SPEC/SOURCES and identify issuer × country × quarterly release vintage; inventory approved ECB survey actual/expected standards, balance sheet debt mix, earnings release, rates, sector returns.
2. Enforce Use October 27, 2026 Q3 release only after dissemination; firm debt composition available from preceding public filing; next-session earliest action. Freeze source versions and release manifest. Missing evidence -> BLOCKED.
3. Create negative fixture Lead BLS placebo, low-bank-dependence negative control, country holdout; verify economic and temporal invariants.
4. Build Country and sector macro logistic model; test against synthetic cost scenario and feasible decisions.
5. Fit Hierarchical panel logit with credit supply/demand separation on train only; compare Shift-share IV with pre-period exposure and sensitivity to instrument validity only on preregistered validation.
6. Score Brier score, calibration, earnings risk, net risk-adjusted overlay on untouched holdout; apply 10% Brier improvement and stable effect across held-out countries; report associations if causal assumptions fail. Record negative/inconclusive outcomes.
7. Emit claim ledger, run manifest, evaluation report and HANDOFF; independent reviewer verifies numerical artifacts and permissions.

No execution authority or unrestricted data access. Reusable skill is a design document.
