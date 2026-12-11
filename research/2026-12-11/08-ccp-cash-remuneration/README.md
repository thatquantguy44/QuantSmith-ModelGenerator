# CCP Cash-Margin Remuneration Opportunity Cost
**Category:** A — Securities finance · **Market:** US cleared repo · **Priority:** 90/100 (editorial) · **Status:** proposal, implementation BLOCKED.

**Problem:** Cash posted as margin may earn different interest than its marginal funding cost; ignoring remuneration distorts cash-versus-security choices.

**Hypothesis and decision:** Accrual-aware choice lowers approved collateral carry 5% relative to fixed cash preference at identical margin coverage.

**Mathematics:** min_x x(r_f−r_c)Δ + Σ_i y_i c_i Δ + transfer_cost; x cash dollars, r_f funding rate, r_c credited margin rate, y_i eligible securities market value, c_i opportunity rate; x+Σ_i(1−h_i)y_i≥M.

**Data contract:** member × margin account × day: balances, credited rates, value dates, eligible securities, haircuts, treasury rates.

**Availability and decision time:** Before authorized daily collateral decision; only published terms and available balances; reconcile realized credits later.

**Baseline:** Fixed cash fraction. **Candidate:** Linear collateral carry optimization. **Advanced:** Scenario recourse for uncertain crediting schedules and liquidity minima.

**Evaluation and falsification:** Net carry, credit residual and coverage; ≥5% lower cost, zero coverage breaches.

**Risk and negative fixtures:** Interest treatment varies by account/CCP; do not assume SOFR remuneration or access to all collateral.

**Capacity, economic value and illustrative ROI:** Illustrative only: total 24-month project cost $140k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $100k after 6 months. Lever: $400m average eligible balance × 2.5bp net savings = $100k/year. Base ROI 7.1%, 50% benefit ROI -46.4%, zero benefit −100%; break-even annual benefit $93.3k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.

**Difficulty / production feasibility:** Medium; conditional on account terms. **Publication potential:** test Accrual-aware choice lowers approved collateral carry 5% relative to fixed cash preference at identical margin coverage. using reproducible synthetic or licensed evidence, report null outcomes; novelty not established by literature review.

**Public first:**
- [NY Fed SOFR data](https://www.newyorkfed.org/markets/reference-rates/sofr) — Published aggregate benchmark; not executable individual repo quotes.
- [NY Fed reference rate methodology](https://www.newyorkfed.org/markets/reference-rates/additional-information-about-reference-rates) — SOFR uses volume-weighted median and publishes selected percentiles.

**Licensed:** Approved eligible security pricing. **Permissioned private:** Current clearing agreement, actual credited interest and collateral balances. Do not commit datasets or private records.

**Proposed reusable stack:** cvxpy,polars,decimal. **Novelty versus archive:** Different from IM attribution, cross-margin offsets and loan rebate floors: remuneration on posted CCP cash.

Research: [SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [EVALS](EVALS.md). AI: [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md).
