# Primary-Dealer Receive/Deliver Fail Imbalance Monitor
**Category:** A — Securities finance · **Market:** US Treasury and agency funding · **Priority:** 94/100 (editorial) · **Status:** proposal, implementation BLOCKED.

**Problem:** Gross fails alone obscure whether reported receiving and delivering failures are asymmetric across security groups.

**Hypothesis and decision:** Lagged signed asymmetry improves next-report-week gross-fail tail warning pinball loss 10% over gross fails alone.

**Mathematics:** S_t=(R_t−D_t)/(R_t+D_t+ε); R,D weekly reported dollar fails; ε>0; Q_.9(log(1+R_next+D_next)) estimated with lagged S and volume.

**Data contract:** week × asset category: cumulative receive/deliver fails, financing volume, release date and revisions.

**Availability and decision time:** First public release after reporting week; forecast next not-yet-published week.

**Baseline:** Trailing gross fails quantile. **Candidate:** Quantile regression with lagged normalized imbalance. **Advanced:** Multivariate state-space regime model with reporting-break indicators.

**Evaluation and falsification:** Pinball loss, alert precision; ≥10% improvement at same false alert rate.

**Risk and negative fixtures:** Fails include outright trades; no inferred dealer identity or causal direction; test category breaks and zero totals.

**Capacity, economic value and illustrative ROI:** Illustrative only: total 24-month project cost $100k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $90k after 4 months. Lever: 400 analyst hours/year × $150 plus $30k assumed net incident prevention = $90k/year. Base ROI 50.0%, 50% benefit ROI -25.0%, zero benefit −100%; break-even annual benefit $60.0k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.

**Difficulty / production feasibility:** Medium; high for public monitoring, not trade signals. **Publication potential:** test Lagged signed asymmetry improves next-report-week gross-fail tail warning pinball loss 10% over gross fails alone. using reproducible synthetic or licensed evidence, report null outcomes; novelty not established by literature review.

**Public first:**
- [NY Fed primary dealer statistics](https://www.newyorkfed.org/markets/counterparties/primary-dealers-statistics) — Weekly cumulative fails to receive and deliver; outright and financing trades are both included.
- [NY Fed SOFR data](https://www.newyorkfed.org/markets/reference-rates/sofr) — Published aggregate benchmark; not executable individual repo quotes.

**Licensed:** Issue-level repo/fail history for secondary validation. **Permissioned private:** Optional approved aggregate exception history for utility attribution. Do not commit datasets or private records.

**Proposed reusable stack:** statsmodels,polars,scipy,duckdb. **Novelty versus archive:** Unlike individual settlement failure cascades or fail-charge chain, aggregate directional surveillance only.

Research: [SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [EVALS](EVALS.md). AI: [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md).
