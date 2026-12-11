# EU Rail Entry and Airline Route Yield Substitution
**Category:** B — Domestic/global quant · **Market:** European short-haul passenger transport equities · **Priority:** 88/100 (editorial) · **Status:** proposal, implementation BLOCKED.

**Problem:** Rail competition can reduce airline pricing power on substitutable corridors, beyond fuel or broad travel demand.

**Hypothesis and decision:** First-service-date rail entry improves route-level airline yield forecasts by 10% over seasonal demand and fuel baselines.

**Mathematics:** Y_rt=α_r+δ_t+Σ_k β_k 1(t−T_r=k)+γZ_rt+ε; Y comparable fare/yield, T actual rail entry date, route/time effects; compare untreated/not-yet-treated routes.

**Data contract:** corridor × month: actual service entry, journey time, passenger counts, historical fares/capacity, fuel, operator exposures.

**Availability and decision time:** At confirmed public entry or timetable publication for prospective forecasting; use as-known dates and releases.

**Baseline:** Seasonal route demand/fuel regression. **Candidate:** Staggered cohort event study and exposure-weighted panel. **Advanced:** Synthetic control with spillover sensitivity and issuer revenue mapping.

**Evaluation and falsification:** Yield MAE, pretrend/placebo checks, ≥10% MAE improvement; no causal claim if identification fails.

**Risk and negative fixtures:** Rail service endogenous to demand, pandemic breaks, fare datasets and itinerary mix incomplete; public annual report lagged.

**Capacity, economic value and illustrative ROI:** Illustrative only: total 24-month project cost $150k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $60k after 8 months. Lever: $50m illustrative equity risk budget × 12bp annual avoided forecast loss = $60k/year. Base ROI -46.7%, 50% benefit ROI -73.3%, zero benefit −100%; break-even annual benefit $112.5k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.

**Difficulty / production feasibility:** High; low-medium until route histories licensed. **Publication potential:** test First-service-date rail entry improves route-level airline yield forecasts by 10% over seasonal demand and fuel baselines. using reproducible synthetic or licensed evidence, report null outcomes; novelty not established by literature review.

**Public first:**
- [European Commission rail market monitoring](https://transport.ec.europa.eu/transport-modes/rail/market_en) — RMMS data collection and policy links; granular corridor-level fares require separate sourcing.
- [Ninth EU rail market monitoring report](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=celex%3A52025DC0439) — Report primarily covers observations through 2022; no contemporaneous route-level treatment panel.

**Licensed:** Historical route fares, airline schedules and seat capacity; railway timetables. **Permissioned private:** Optional approved issuer route exposure model. Do not commit datasets or private records.

**Proposed reusable stack:** linearmodels,statsmodels,polars. **Novelty versus archive:** Earlier airline jet fuel project concerns input costs; this targets modal demand competition.

Research: [SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [EVALS](EVALS.md). AI: [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md).
