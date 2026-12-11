# Loan Minimum-Fee and Invoice Aggregation Assurance
**Category:** A — Securities finance · **Market:** Global agent securities lending · **Priority:** 89/100 (editorial) · **Status:** proposal, implementation BLOCKED.

**Problem:** Per-line versus per-invoice minima and currency rounding can cause systematic billing errors even with correct rates and quantities.

**Hypothesis and decision:** Contract-scope-aware aggregation catches all seeded minimum-fee misapplications and cuts verified invoice adjustment dollars 20%.

**Mathematics:** I_g=max(m_g,Σ_{i∈g} a_i) if approved group rule; m minimum dollars, a unrounded accrual; otherwise approved per-line rule; apply currency rounding once at defined boundary.

**Data contract:** invoice group × contract × loan line: accruals, currency, group key, minimum fee, rounding convention, amendments.

**Availability and decision time:** At invoice generation using effective approved schedule known by cutoff.

**Baseline:** Round each line and sum. **Candidate:** Decimal contractual grouping evaluator. **Advanced:** Symbolic equivalence tests across tiers, minima and credit notes.

**Evaluation and falsification:** Adjustment dollar MAE, exact cent matches; ≥20% fewer verified errors and all seeded boundary cases caught.

**Risk and negative fixtures:** Minimum may not apply to credits, netting or all counterparties; missing schedule means abstain.

**Capacity, economic value and illustrative ROI:** Illustrative only: total 24-month project cost $85k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $90k after 3 months. Lever: 1,500 invoice exceptions × $60 avoidable net cost = $90k/year. Base ROI 85.3%, 50% benefit ROI -7.4%, zero benefit −100%; break-even annual benefit $48.6k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.

**Difficulty / production feasibility:** Low-medium; high synthetic feasibility. **Publication potential:** test Contract-scope-aware aggregation catches all seeded minimum-fee misapplications and cuts verified invoice adjustment dollars 20%. using reproducible synthetic or licensed evidence, report null outcomes; novelty not established by literature review.

**Public first:**
- [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Public submissions and XBRL financial facts; full text and issuer disclosure timestamps need separate parsing.

**Licensed:** No market data required for synthetic engine; reference FX if needed. **Permissioned private:** Approved fee schedule, invoice grouping and adjudications. Do not commit datasets or private records.

**Proposed reusable stack:** decimal,duckdb,hypothesis,z3. **Novelty versus archive:** Distinct from rate amendment and loan dust-lot consolidation: fixed invoice fee scope and rounding, no trade modification.

Research: [SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [EVALS](EVALS.md). AI: [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md).
