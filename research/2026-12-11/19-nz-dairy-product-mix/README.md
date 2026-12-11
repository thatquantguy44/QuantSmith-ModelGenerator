# New Zealand Dairy Auction Product-Mix and NZD Risk
**Category:** B — Domestic/global quant · **Market:** New Zealand dairy exporters, NZD and commodities · **Priority:** 89/100 (editorial) · **Status:** proposal, implementation BLOCKED.

**Problem:** Headline auction index mixes products with different importance for exporter revenue and margins.

**Hypothesis and decision:** Predefined export-basket price surprises improve next-month NZD or exporter revenue-risk forecast MAE 10% versus aggregate auction change.

**Mathematics:** S_t=Σ_p w_{p,t−1}[Δlog P_pt−E_{t−1}Δlog P_pt]; P USD/tonne per product/contract, w pre-event fixed normalized product weight; Σw=1.

**Data contract:** auction event × product × delivery period: product price, supply/volume, timestamp, historical basket, FX.

**Availability and decision time:** At published event results, next executable market session; weights pre-event and never contemporaneous sold mix.

**Baseline:** Headline GDT index change + FX persistence. **Candidate:** Fixed-basket distributed lag. **Advanced:** Hierarchical product/tenor state-space with composition uncertainty.

**Evaluation and falsification:** NZD volatility/revenue forecast MAE, net hedge cost; ≥10% improvement across held-out events.

**Risk and negative fixtures:** Selection of traded products, contract month changes, FX reaction before result access; no fill claim.

**Capacity, economic value and illustrative ROI:** Illustrative only: total 24-month project cost $110k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $80k after 5 months. Lever: $40m illustrative eligible hedge exposure × 20bp annual net benefit = $80k/year. Base ROI 15.2%, 50% benefit ROI -42.4%, zero benefit −100%; break-even annual benefit $69.5k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.

**Difficulty / production feasibility:** Medium; high public prototype, licensed execution conditional. **Publication potential:** test Predefined export-basket price surprises improve next-month NZD or exporter revenue-risk forecast MAE 10% versus aggregate auction change. using reproducible synthetic or licensed evidence, report null outcomes; novelty not established by literature review.

**Public first:**
- [Global Dairy Trade event results](https://www.globaldairytrade.info/en/product-results) — Product-level results and quantities; historical release snapshots must be acquired.
- [ECB exchange reference rates](https://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/index.es.html) — Indicative reference rates normally updated around 16:00 CET, not transaction prices.

**Licensed:** Executable NZD forwards, export company financial data and historical auction archives. **Permissioned private:** Optional approved hedge exposure. Do not commit datasets or private records.

**Proposed reusable stack:** polars,statsmodels,pymc. **Novelty versus archive:** Distinct from Korean semiconductor unit-value/volume and palm/soy substitution: dairy auction contract mix and FX risk.

Research: [SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [EVALS](EVALS.md). AI: [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md).
