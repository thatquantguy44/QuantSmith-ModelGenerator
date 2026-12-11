# US Earnings Guidance Interval Calibration
**Category:** B — Domestic/global quant · **Market:** US listed equities · **Priority:** 97/100 (editorial) · **Status:** proposal, implementation BLOCKED.

**Problem:** Management guidance ranges are not necessarily calibrated probabilistic intervals; comparing midpoints loses information.

**Hypothesis and decision:** Issuer/sector-specific calibrated intervals improve next-quarter earnings interval score 10% over unadjusted guidance, at ≥70% coverage of eligible issuers.

**Mathematics:** S_α(l,u;y)=(u−l)+(2/α)(l−y)_++(2/α)(y−u)_+; l,u calibrated bounds, y comparable reported metric, α nominal miscoverage; require l≤u.

**Data contract:** issuer × metric × filing accession: guidance range, basis, fiscal period, release time, subsequent first reported outcome.

**Availability and decision time:** After first verified public guidance; corrections become new events; outcome never input.

**Baseline:** Unadjusted guidance endpoints with stated nominal calibration assumption. **Candidate:** Hierarchical conformal calibration stratified by metric and horizon. **Advanced:** Distributional regression with selective prediction and revision hazard.

**Evaluation and falsification:** Interval score, empirical coverage, extraction precision ≥98%; ≥10% score improvement at ≥70% eligible coverage.

**Risk and negative fixtures:** Non-GAAP definition changes, selective guidance and withdrawn guidance, fiscal periods; include delistings.

**Capacity, economic value and illustrative ROI:** Illustrative only: total 24-month project cost $120k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $140k after 5 months. Lever: 800 research hours × $125 plus $40k assumed avoided forecast errors = $140k/year. Base ROI 84.7%, 50% benefit ROI -7.6%, zero benefit −100%; break-even annual benefit $75.8k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.

**Difficulty / production feasibility:** Medium; high public filing prototype. **Publication potential:** test Issuer/sector-specific calibrated intervals improve next-quarter earnings interval score 10% over unadjusted guidance, at ≥70% coverage of eligible issuers. using reproducible synthetic or licensed evidence, report null outcomes; novelty not established by literature review.

**Public first:**
- [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Public submissions and XBRL financial facts; full text and issuer disclosure timestamps need separate parsing.

**Licensed:** Licensed point-in-time consensus and market data for incremental pricing study. **Permissioned private:** Optional approved research forecast logs. Do not commit datasets or private records.

**Proposed reusable stack:** pydantic,polars,scikit-learn,statsmodels. **Novelty versus archive:** Unlike ATM dilution or segment disclosure, interval calibration and guidance-to-realization metric identity.

Research: [SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [EVALS](EVALS.md). AI: [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md).
