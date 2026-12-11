# Poland EU Recovery Disbursement to Construction Backlog
**Category:** B — Domestic/global quant · **Market:** Poland, Central European infrastructure equities · **Priority:** 94/100 (editorial) · **Status:** proposal, implementation BLOCKED.

**Problem:** Announced funding is often mistaken for actual disbursement or project revenue.

**Hypothesis and decision:** Payment and milestone states improve two-quarter contractor order-book growth forecast MAE 10% over announced funding totals.

**Mathematics:** B_it=Σ_p e_ip Σ_s a_ps 1(status_s known≤t); e pre-event exposure weight, a EUR authorized/disbursed amount, separate states to avoid double count; estimate growth vs B.

**Data contract:** project/milestone × dated decision × issuer: payment request, authorization, actual disbursement, award, backlog, EUR/PLN.

**Availability and decision time:** At publication of official decision; do not treat approval as cash receipt.

**Baseline:** Announced national program total plus lagged backlog. **Candidate:** Multi-state milestone ledger and distributed lag panel. **Advanced:** Hierarchical project-to-firm exposure intervals and matched event study.

**Evaluation and falsification:** Backlog MAE, evidence-state precision ≥98%; ≥10% MAE improvement across issuer holdouts.

**Risk and negative fixtures:** No reliable allocation to specific company; avoid double counting amendments; staggered macro confounding.

**Capacity, economic value and illustrative ROI:** Illustrative only: total 24-month project cost $115k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $90k after 5 months. Lever: 600 analyst hours × $120 + $18k assumed avoided errors = $90k/year. Base ROI 23.9%, 50% benefit ROI -38.0%, zero benefit −100%; break-even annual benefit $72.6k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.

**Difficulty / production feasibility:** Medium-high; high official event ledger, conditional issuer mapping. **Publication potential:** test Payment and milestone states improve two-quarter contractor order-book growth forecast MAE 10% over announced funding totals. using reproducible synthetic or licensed evidence, report null outcomes; novelty not established by literature review.

**Public first:**
- [European Commission Poland recovery plan and payment decisions](https://reforms-investments.ec.europa.eu/recovery-and-resilience-facility-1/country-pages/polands-recovery-and-resilience-plan_en) — Separately documents payment requests, decisions and plan amendments.
- [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Public submissions and XBRL financial facts; full text and issuer disclosure timestamps need separate parsing.

**Licensed:** Historical Warsaw equity prices and local contractor disclosures where licensed. **Permissioned private:** Approved issuer coverage mapping if applicable. Do not commit datasets or private records.

**Proposed reusable stack:** duckdb,pydantic,polars,statsmodels. **Novelty versus archive:** Different from Mexico nearshoring or trade shocks: funding-to-procurement stage transitions.

Research: [SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [EVALS](EVALS.md). AI: [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md).
