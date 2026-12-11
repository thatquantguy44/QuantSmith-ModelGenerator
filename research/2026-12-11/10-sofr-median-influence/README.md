# SOFR Volume-Median Influence and Clearing-Mix Sensitivity
**Category:** A — Securities finance · **Market:** US Treasury repo benchmark risk · **Priority:** 88/100 (editorial) · **Status:** proposal, implementation BLOCKED.

**Problem:** A stable median can conceal sensitivity to marginal changes in volume distribution around its central rank.

**Hypothesis and decision:** Public percentile-based sensitivity bands improve next-release SOFR move calibration versus rate persistence; microdata counterfactuals explicitly conditional.

**Mathematics:** m=inf{r:F_w(r)≥0.5}; F_w(r)=Σ_j v_j1(r_j≤r)/Σv_j; perturbed F=(1−a)F+aG for added-volume share a∈[0,1], scenario CDF G.

**Data contract:** business day × rate percentile: published SOFR quantiles/volume; optional eligible transaction rates/weights.

**Availability and decision time:** After actual benchmark release; freeze vintage and model next release; no intraday assumption.

**Baseline:** Persistence and trailing median move. **Candidate:** Partial-identification bounds using published quantiles. **Advanced:** Weighted empirical CDF perturbation on authorized eligible trades.

**Evaluation and falsification:** Interval coverage at least 90% for nominal 90% bands and ≥10% lower interval score vs baseline; no claim of exact influence with aggregates.

**Risk and negative fixtures:** Quantile interpolation not identified; compositional filtering, unknown G, benchmark revisions; compare wide honest bounds.

**Capacity, economic value and illustrative ROI:** Illustrative only: total 24-month project cost $115k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $90k after 5 months. Lever: 500 analyst hours × $140 net plus $20k assumed monitoring utility = $90k/year. Base ROI 23.9%, 50% benefit ROI -38.0%, zero benefit −100%; break-even annual benefit $72.6k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.

**Difficulty / production feasibility:** Medium-high; high public bounds prototype, microdata blocked. **Publication potential:** test Public percentile-based sensitivity bands improve next-release SOFR move calibration versus rate persistence using reproducible synthetic or licensed evidence, report null outcomes; novelty not established by literature review.

**Public first:**
- [NY Fed reference rate methodology](https://www.newyorkfed.org/markets/reference-rates/additional-information-about-reference-rates) — SOFR uses volume-weighted median and publishes selected percentiles.
- [NY Fed SOFR data](https://www.newyorkfed.org/markets/reference-rates/sofr) — Published aggregate benchmark; not executable individual repo quotes.
- [OFR analysis of potential clearing effect on SOFR, October 20 2026](https://www.financialresearch.gov/the-ofr-blog/2026/10/20/how-treasury-clearing-rule-repo-affect-sofr/) — Research scenario about changes to benchmark inputs, not a forecast of actual clearing volumes.

**Licensed:** Eligible transaction-level market data if accessible under license. **Permissioned private:** Optional approved scenario weights; no regulator microdata assumed. Do not commit datasets or private records.

**Proposed reusable stack:** numpy,scipy,polars,statsmodels. **Novelty versus archive:** Different from benchmark outage monitor and fragmentation nowcast: distributional perturbation of benchmark statistic.

Research: [SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [EVALS](EVALS.md). AI: [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md).
