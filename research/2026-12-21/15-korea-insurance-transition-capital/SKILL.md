---
name: korea-insurance-transition-capital
description: Research korea insurance transition capital with point-in-time evidence and falsification.
---

# 15 — Korea Insurer K-ICS Transitional-Capital Dependence

**B — Domestic/global quant | Korean insurance equities and credit | Priority 93/100 | Proposal only**

Trigger when analyst requests Korea Insurer K-ICS Transitional-Capital Dependence. Require {decision_at, universe, approved_sources, rights, horizon, cost_config}. (1) Validate insurer_id, available_capital, required_capital, relief type and amount, disclosure date, capital action against schema and clock: Use Dec 10 release for Sep-end ratios only after publication; approved transition schedule frozen by vintage. (2) Compute For reported available A and required R, ratio S=A/R. Under independently documented relief effects a,r, S0=(A-a)/(R-r) where R-r>0; if only ranges known, compute bounds; classify future dividend reduction/capital issue using lagged S0 and controls. (3) compare Headline reported solvency ratio and Bounded transition-adjusted logistic panel, challenger Hierarchical stress survival with changing relief schedule. (4) Run Mix before/after relief, denominator zero, retroactive phase-out knowledge; assess Brier, interval coverage, capital-action recall. (5) Report evidence, constraints, scenario economics and go/no-go: Transition-adjusted solvency features improve four-quarter capital-action Brier score by 10% versus headline K-ICS alone. Missing fields/permissions => BLOCKED; never guess or execute. Outputs: manifest.json, hypothesis.md, evaluation.md, evidence.jsonl (proposed, not created).
