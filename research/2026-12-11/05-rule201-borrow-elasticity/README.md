# Rule 201 Trigger and Stock-Loan Demand Elasticity
**Category:** A — Securities finance · **Market:** US listed equities · **Priority:** 93/100 (editorial) · **Status:** proposal, implementation BLOCKED.

**Problem:** Price-test activation can change immediate short-selling demand; borrow requests may shift differently than trading volume.

**Hypothesis and decision:** Near-threshold matched trigger events improve next-day locate-arrival forecasts 10% over returns and volume alone; causal label only if diagnostics pass.

**Mathematics:** Y_i=α+τT_i+f(x_i)+γZ_i+ε_i; x intraday minimum return relative to −10%, T official trigger status, Y next-session eligible locate count; restrict symmetric bandwidth and pre-event Z.

**Data contract:** security × timestamp: official restriction activation, quote/trade history, locates, security master incl delistings.

**Availability and decision time:** At verified trigger timestamp or next open; never use final intraday low to decide earlier.

**Baseline:** Return/volume Poisson count model. **Candidate:** Threshold-local event panel with matching. **Advanced:** Local randomization RD sensitivity, competing risk and heterogeneous demand.

**Evaluation and falsification:** Count deviance, fill noninferiority; ≥10% lower deviance, density/balance and placebo checks; otherwise predictive only.

**Risk and negative fixtures:** Price crossing endogenous; repeated triggers, halts, exceptions and close-to-close misclassification.

**Capacity, economic value and illustrative ROI:** Illustrative only: total 24-month project cost $150k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $100k after 7 months. Lever: $500m eligible avg inventory × 2bp annual incremental net fee = $100k/year, only if live shadow confirms. Base ROI -5.6%, 50% benefit ROI -52.8%, zero benefit −100%; break-even annual benefit $105.9k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.

**Difficulty / production feasibility:** High; conditional on access and identification. **Publication potential:** test Near-threshold matched trigger events improve next-day locate-arrival forecasts 10% over returns and volume alone using reproducible synthetic or licensed evidence, report null outcomes; novelty not established by literature review.

**Public first:**
- [SEC Rule 201 staff FAQ](https://www.sec.gov/rules-regulations/staff-guidance/trading-markets-frequently-asked-questions-7) — Price test applies after a 10% decline for remainder of that day and following day, subject to exceptions.

**Licensed:** Historical consolidated prices and official restriction event feed. **Permissioned private:** Approved timestamped locate arrivals and fill logs. Do not commit datasets or private records.

**Proposed reusable stack:** statsmodels,linearmodels,scipy,polars. **Novelty versus archive:** Distinct from Reg SHO locate evidence audit and borrow-scarcity depth causality; price-test event to loan demand.

Research: [SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [EVALS](EVALS.md). AI: [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md).
