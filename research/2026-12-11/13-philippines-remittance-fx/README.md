# Philippines Remittance Origin Mix and PHP Risk
**Category:** B — Domestic/global quant · **Market:** Philippines and major remittance-origin economies · **Priority:** 95/100 (editorial) · **Status:** proposal, implementation BLOCKED.

**Problem:** Headline USD remittance growth mixes source-country currency valuation, seasonal transfers and real income.

**Hypothesis and decision:** Origin-weighted, lag-safe remittance innovations improve next-month PHP realized-volatility forecasts 10% over FX and seasonality.

**Mathematics:** z_t=Σ_c w_{c,t−1}[Δlog R_{c,t}−season_c−Δlog FX_c]; R USD remittance, FX_c USD per source currency, w trailing available share; treat as proxy not exact origin conversion.

**Data contract:** country/source × reference month: BSP USD remittances, published time, source exchange rates, local FX.

**Availability and decision time:** At observed public monthly release, forecast following 30 days; not the reference month.

**Baseline:** AR seasonal PHP volatility. **Candidate:** Origin-weighted distributed lag. **Advanced:** Mixed-frequency hierarchical state-space with routing and conversion uncertainty.

**Evaluation and falsification:** Volatility MAE, calibration and FX hedge RMSE; ≥10% error reduction and stable sign on held-out regimes.

**Risk and negative fixtures:** Reported sending countries may be intermediary banks; USD denomination need not equal source currency; apply zero/missing handling.

**Capacity, economic value and illustrative ROI:** Illustrative only: total 24-month project cost $125k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $90k after 6 months. Lever: $50m eligible hedge exposure × 18bp assumed net annual benefit = $90k/year. Base ROI 8.0%, 50% benefit ROI -46.0%, zero benefit −100%; break-even annual benefit $83.3k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.

**Difficulty / production feasibility:** Medium-high; high public monitor, execution conditional. **Publication potential:** test Origin-weighted, lag-safe remittance innovations improve next-month PHP realized-volatility forecasts 10% over FX and seasonality. using reproducible synthetic or licensed evidence, report null outcomes; novelty not established by literature review.

**Public first:**
- [BSP overseas Filipino cash remittances table](https://www.bsp.gov.ph/Statistics/External/ofw2.aspx) — Country/source monthly USD cash remittances; reference period is not release date.
- [ECB exchange reference rates](https://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/index.es.html) — Indicative reference rates normally updated around 16:00 CET, not transaction prices.

**Licensed:** Executable PHP NDF/spot and macro calendars. **Permissioned private:** Approved aggregate hedging exposure only. Do not commit datasets or private records.

**Proposed reusable stack:** statsmodels,pymc,polars. **Novelty versus archive:** Unlike EM IIP fragility and RMB fixing, household transfer composition and realized FX risk.

Research: [SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [EVALS](EVALS.md). AI: [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md).
