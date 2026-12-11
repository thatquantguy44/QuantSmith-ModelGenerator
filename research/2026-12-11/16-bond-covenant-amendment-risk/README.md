# US Corporate Bond Covenant Amendment Risk
**Category:** B — Domestic/global quant · **Market:** US corporate credit · **Priority:** 92/100 (editorial) · **Status:** proposal, implementation BLOCKED.

**Problem:** Bond indenture amendments can change creditor protections without changes in headline leverage ratios.

**Hypothesis and decision:** Evidence-coded amendments improve twelve-month adverse credit-event Brier score 10% over rating/leverage baseline.

**Mathematics:** logit p=α+βΔC+γZ; ΔC vector of approved clause-state changes, Z pre-event credit covariates; no inferred legal effect from extraction alone.

**Data contract:** issuer × issue × indenture version: executed/amended documents, filing timestamps, approved clause taxonomy, credit events.

**Availability and decision time:** At filed amendment timestamp and independently approved mapping; future agreement or outcome excluded.

**Baseline:** Rating/leverage logistic. **Candidate:** Clause-difference extraction + hierarchical hazard. **Advanced:** Competing-risk survival with partial identification of ambiguous clauses.

**Evaluation and falsification:** Brier, calibration, ≥98% clause evidence precision; ≥10% Brier gain and no unsupported clause classification.

**Risk and negative fixtures:** Amendments endogenous to distress; missing exhibits and applicability, legal uncertainty; avoid causal claim.

**Capacity, economic value and illustrative ROI:** Illustrative only: total 24-month project cost $145k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $100k after 7 months. Lever: 500 analyst hours × $150 + $25k assumed review savings = $100k/year. Base ROI -2.3%, 50% benefit ROI -51.1%, zero benefit −100%; break-even annual benefit $102.4k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.

**Difficulty / production feasibility:** High; medium due legal and document coverage. **Publication potential:** test Evidence-coded amendments improve twelve-month adverse credit-event Brier score 10% over rating/leverage baseline. using reproducible synthetic or licensed evidence, report null outcomes; novelty not established by literature review.

**Public first:**
- [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Public submissions and XBRL financial facts; full text and issuer disclosure timestamps need separate parsing.

**Licensed:** Licensed bond pricing, rating history and default datasets. **Permissioned private:** Optional approved legal review labels. Do not commit datasets or private records.

**Proposed reusable stack:** pydantic,polars,lifelines,statsmodels. **Novelty versus archive:** Different from Chapter 11 DIP waterfall: pre-distress contract changes and prospective credit risk.

Research: [SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [EVALS](EVALS.md). AI: [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md).
