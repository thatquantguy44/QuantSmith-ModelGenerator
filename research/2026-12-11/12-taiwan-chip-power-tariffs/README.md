# Taiwan Semiconductor Electricity Tariff Pass-Through
**Category:** B — Domestic/global quant · **Market:** Taiwan semiconductor foundries and supply chain · **Priority:** 96/100 (editorial) · **Status:** proposal, implementation BLOCKED.

**Problem:** Electricity price changes impact fabrication costs heterogeneously depending on power intensity and contractual pass-through.

**Hypothesis and decision:** Predetermined energy-intensity × tariff changes improve next-quarter gross-margin MAE 10% versus FX, utilization and revenue growth alone.

**Mathematics:** ΔGM_i=α_i+β e_i Δp_t+γZ_i+ε; e kWh per revenue dollar, Δp tariff USD/kWh after conversion; implied margin impact dimensionless; use bounds when e missing.

**Data contract:** issuer × quarter × tariff class: public tariff notices, power consumption/disclosures, revenue, capacity utilization, FX.

**Availability and decision time:** After verified tariff announcement and relevant filing publication; treatment dates separate from implementation.

**Baseline:** Lagged margin + utilization + FX panel. **Candidate:** Exposure-weighted panel with tariff effective-date events. **Advanced:** Partial-identification bounds and causal event study with matched non-exposed peers.

**Evaluation and falsification:** Margin MAE, out-of-issuer error; ≥10% improvement and sign stability; no causal claim absent parallel trends.

**Risk and negative fixtures:** Tariff exposure and electricity intensity often undisclosed, contracts and energy hedges differ, customer price resets.

**Capacity, economic value and illustrative ROI:** Illustrative only: total 24-month project cost $145k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $100k after 7 months. Lever: $50m illustrative risk budget × 20bp annual avoided modeling loss = $100k/year; no trading alpha assumed. Base ROI -2.3%, 50% benefit ROI -51.1%, zero benefit −100%; break-even annual benefit $102.4k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.

**Difficulty / production feasibility:** High; medium, official tariff series verification BLOCKED. **Publication potential:** test Predetermined energy-intensity × tariff changes improve next-quarter gross-margin MAE 10% versus FX, utilization and revenue growth alone. using reproducible synthetic or licensed evidence, report null outcomes; novelty not established by literature review.

**Public first:**
- [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Public submissions and XBRL financial facts; full text and issuer disclosure timestamps need separate parsing.
- [ECB exchange reference rates](https://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/index.es.html) — Indicative reference rates normally updated around 16:00 CET, not transaction prices.

**Licensed:** Taiwan point-in-time market prices and historical electricity tariff schedules if licensed. **Permissioned private:** Optional approved exposure mapping; authoritative tariff archives must be verified separately. Do not commit datasets or private records.

**Proposed reusable stack:** polars,statsmodels,linearmodels,cvxpy. **Novelty versus archive:** Different from AI power-capex and Korean chip exports: regulated input cost pass-through to operating margins.

Research: [SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [EVALS](EVALS.md). AI: [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md).
