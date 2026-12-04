---
name: offshore-issuance-nationality-risk
description: "Design and evaluate Offshore Corporate Issuance Nationality Misclassification Risk using point-in-time evidence and independently checked baseline."
---
# Reusable skill
Trigger: research request to improve country risk screening by mapping issuer nationality and currency before sovereign/sector credit limits.

1. Read SPEC/SOURCES and identify country × currency × maturity bucket × vintage quarter; inventory approved BIS IDS residence/nationality series, maturities, currencies, FX and credit spread proxies, country GDP and rates.
2. Enforce Use public BIS vintage release, not reference quarter; next eligible local market decision. Freeze source versions and release manifest. Missing evidence -> BLOCKED.
3. Create negative fixture Offshore conduit scenario, currency valuation shock, zero denominator, no hedge assumption; verify economic and temporal invariants.
4. Build Residence-only debt ratio and macro controls; test against synthetic cost scenario and feasible decisions.
5. Fit Hierarchical panel local projection using residence-nationality gaps on train only; compare Multilevel currency valuation decomposition with robust missing-country shrinkage only on preregistered validation.
6. Score Spread forecast MAE, rank stability, coverage, hedge-adjusted economic test on untouched holdout; apply 10% out-of-sample MAE improvement and robust results under FX valuation adjustment; no trade without executable spreads. Record negative/inconclusive outcomes.
7. Emit claim ledger, run manifest, evaluation report and HANDOFF; independent reviewer verifies numerical artifacts and permissions.

No execution authority or unrestricted data access. Reusable skill is a design document.
