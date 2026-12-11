# Securities-Lending Fee Currency Translation Attribution
**Category:** A — Securities finance · **Market:** USD/EUR/GBP/JPY global stock loan · **Priority:** 96/100 (editorial) · **Status:** proposal, implementation BLOCKED.

**Problem:** Reporting-currency revenue changes blend local fee economics, price movements and currency conversion.

**Hypothesis and decision:** Exact translation attribution reduces unexplained P&L residual by 90% and flags FX-vintage errors before desk performance attribution.

**Mathematics:** Δ(FX×L)=FX_0ΔL+L_0ΔFX+ΔFXΔL; L local fee accrual, FX reporting currency per local unit; contributions sum exactly to total.

**Data contract:** loan × currency × day: local accrual, reporting FX source, conversion policy, booking and corrections.

**Availability and decision time:** At daily reporting cut use only rates actually published/approved; later FX fixes create new snapshots.

**Baseline:** Compare USD revenue day-over-day. **Candidate:** Decimal exact decomposition with separately reported interaction. **Advanced:** Symmetric Shapley decomposition of quantity, fee, price and FX with versioned rate lineage.

**Evaluation and falsification:** Residual dollars and exception precision; ≥90% residual reduction, exact synthetic identity to cent.

**Risk and negative fixtures:** Inverse currency quote, mismatched timezone, rounded values, holiday carry; ECB reference is not a fill.

**Capacity, economic value and illustrative ROI:** Illustrative only: total 24-month project cost $90k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $120k after 3 months. Lever: 1,200 annual investigations × $100 net avoidable effort = $120k/year. Base ROI 133.3%, 50% benefit ROI 16.7%, zero benefit −100%; break-even annual benefit $51.4k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.

**Difficulty / production feasibility:** Low-medium; high synthetic feasibility. **Publication potential:** test Exact translation attribution reduces unexplained P&L residual by 90% and flags FX-vintage errors before desk performance attribution. using reproducible synthetic or licensed evidence, report null outcomes; novelty not established by literature review.

**Public first:**
- [ECB exchange reference rates](https://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/index.es.html) — Indicative reference rates normally updated around 16:00 CET, not transaction prices.

**Licensed:** Licensed executable conversion rates if evaluating actual FX execution. **Permissioned private:** Loan-level currency accruals and approved accounting FX policy. Do not commit datasets or private records.

**Proposed reusable stack:** decimal,polars,duckdb,hypothesis. **Novelty versus archive:** Different from collateral FX hedging and lending yield attribution: reporting currency translation conservation.

Research: [SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [EVALS](EVALS.md). AI: [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md).
