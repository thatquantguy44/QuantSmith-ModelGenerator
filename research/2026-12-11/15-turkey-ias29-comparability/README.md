# Turkey IAS 29 Monetary Gain/Loss Comparability
**Category:** B — Domestic/global quant · **Market:** Turkey and international IFRS equity investors · **Priority:** 93/100 (editorial) · **Status:** proposal, implementation BLOCKED.

**Problem:** Inflation restatement and monetary gains/losses complicate comparing profitability across periods and firms.

**Hypothesis and decision:** Evidence-grounded comparable operating profit improves next-quarter real operating cash flow forecast MAE 10% over nominal reported margin.

**Mathematics:** P_real=Σ_j P_j I_T/I_j for eligible historical amounts; I price index; net monetary gain/loss G retained separately; no double restatement; use issuer reported policy.

**Data contract:** issuer × fiscal period × filing version: inflation indices, restated line items, monetary result, cash flow, functional currency.

**Availability and decision time:** After official filing and index release; prior vintages remain unchanged.

**Baseline:** Reported nominal/raw margin ranking. **Candidate:** Accounting normalization with reconciliation and abstention. **Advanced:** Measurement-error panel with uncertain exposure to monetary assets.

**Evaluation and falsification:** Reconciliation residual and cash-flow MAE; ≥98% extraction precision, ≥10% MAE improvement at ≥60% coverage.

**Risk and negative fixtures:** Applying restatement twice, functional currency mismatch, IFRS changes; missing disclosed index or policy means block.

**Capacity, economic value and illustrative ROI:** Illustrative only: total 24-month project cost $130k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $100k after 6 months. Lever: 700 analyst hours × $120 + $16k research rework = $100k/year. Base ROI 15.4%, 50% benefit ROI -42.3%, zero benefit −100%; break-even annual benefit $86.7k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.

**Difficulty / production feasibility:** High; medium until filing/index history verified. **Publication potential:** test Evidence-grounded comparable operating profit improves next-quarter real operating cash flow forecast MAE 10% over nominal reported margin. using reproducible synthetic or licensed evidence, report null outcomes; novelty not established by literature review.

**Public first:**
- [IFRS IAS 29 overview](https://www.ifrs.org/issued-standards/list-of-standards/ias-29-financial-reporting-in-hyperinflationary-economies/) — Restatement in end-period purchasing-power units and separate monetary gain/loss disclosure.
- [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Public submissions and XBRL financial facts; full text and issuer disclosure timestamps need separate parsing.

**Licensed:** Turkey financial filings, historical price index and security prices where licensed. **Permissioned private:** Optional approved accounting classifications. Do not commit datasets or private records.

**Proposed reusable stack:** decimal,pydantic,duckdb,statsmodels. **Novelty versus archive:** Different from intangible depreciation and XBRL cash-conversion restatements: inflation accounting regime comparability.

Research: [SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [EVALS](EVALS.md). AI: [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md).
