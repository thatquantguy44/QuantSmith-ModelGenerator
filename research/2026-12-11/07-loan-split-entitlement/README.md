# Stock Split Loan Entitlement Quantity Reconciliation
**Category:** A — Securities finance · **Market:** US equity lending · **Priority:** 91/100 (editorial) · **Status:** proposal, implementation BLOCKED.

**Problem:** Split ratios and fractional settlement can produce inconsistent post-event loan quantities and claims.

**Hypothesis and decision:** Rational-arithmetic event replay catches all seeded quantity mismatches and reduces false exceptions 25% against rounded balance checks.

**Mathematics:** q*=q_old a/b; q_int=approved_round(q*); f=q*−q_int; q_int+f=q*, with cash-in-lieu valued only if separately authorized.

**Data contract:** loan × event × allocation: official ratio numerator/denominator, effective date, receipt, entitlement, fractional disposition, corrections.

**Availability and decision time:** At event notice for provisional check; final reconciliation only when confirmed allocation available.

**Baseline:** Rounded post-split quantity check. **Candidate:** Rational-number entitlement ledger. **Advanced:** Property-based multi-event graph with reverse-split and symbol transition replay.

**Evaluation and falsification:** 100% seeded mismatches, ≥25% fewer false escalations, zero duplicate claims.

**Risk and negative fixtures:** Reverse split, fractional rules differ, late correction, special distributions; do not assume universal rounding.

**Capacity, economic value and illustrative ROI:** Illustrative only: total 24-month project cost $95k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $110k after 4 months. Lever: 1,000 exceptions/year × $110 net effort/error avoidance = $110k. Base ROI 93.0%, 50% benefit ROI -3.5%, zero benefit −100%; break-even annual benefit $57.0k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.

**Difficulty / production feasibility:** Medium; high synthetic feasibility. **Publication potential:** test Rational-arithmetic event replay catches all seeded quantity mismatches and reduces false exceptions 25% against rounded balance checks. using reproducible synthetic or licensed evidence, report null outcomes; novelty not established by literature review.

**Public first:**
- [DTCC distributions service](https://www.dtcc.com/products-and-services/asset-services/corporate-actions-processing/distributions) — Service includes stock splits and other distribution events; participant entitlements are access controlled.
- [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Public submissions and XBRL financial facts; full text and issuer disclosure timestamps need separate parsing.

**Licensed:** Corporate action data feeds and security master history. **Permissioned private:** Authorized loan quantity/entitlement records and agreements. Do not commit datasets or private records.

**Proposed reusable stack:** fractions,decimal,polars,hypothesis. **Novelty versus archive:** Prior manufactured-dividend research focused payment economics; this focuses physical share/claim conservation.

Research: [SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [EVALS](EVALS.md). AI: [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md).
