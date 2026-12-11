# Official Gold Reserve Quantity versus Valuation Factor
**Category:** B — Domestic/global quant · **Market:** Global gold, real rates and reserve holders · **Priority:** 90/100 (editorial) · **Status:** proposal, implementation BLOCKED.

**Problem:** Rising dollar value of official gold may reflect price appreciation instead of net purchases.

**Hypothesis and decision:** Quantity-adjusted reported reserve changes improve monthly gold return forecast or risk score 5% over real yields and USD alone; reject tradability without cost evidence.

**Mathematics:** ΔV=P_0ΔQ+Q_0ΔP+ΔQΔP; V USD, P USD per ounce, Q monetary gold ounces; if Q derived, flag valuation basis and breaks.

**Data contract:** country × reserve reporting period: gold quantity/value, publication date, gold spot, real rates, coverage.

**Availability and decision time:** After each country's actual release; asynchronous countries not backfilled before publication.

**Baseline:** Real yield and USD monthly regression. **Candidate:** Quantity/valuation decomposition with lag-safe panel. **Advanced:** Mixed-frequency latent flow model with country reporting uncertainty.

**Evaluation and falsification:** Out-of-sample RMSE, calibration, net-cost simulation; ≥5% RMSE improvement; publication-delay placebo.

**Risk and negative fixtures:** Valuation methods differ, swaps and reclassification, missing official reporters; changes not necessarily market purchases.

**Capacity, economic value and illustrative ROI:** Illustrative only: total 24-month project cost $125k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $80k after 6 months. Lever: $50m illustrative exposure × 16bp annual net research/hedge value = $80k/year. Base ROI -4.0%, 50% benefit ROI -52.0%, zero benefit −100%; break-even annual benefit $83.3k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.

**Difficulty / production feasibility:** Medium-high; medium quantity vintage availability. **Publication potential:** test Quantity-adjusted reported reserve changes improve monthly gold return forecast or risk score 5% over real yields and USD alone using reproducible synthetic or licensed evidence, report null outcomes; novelty not established by literature review.

**Public first:**
- [IMF International Reserves and Foreign Currency Liquidity](https://data.imf.org/Datasets/IRFCL) — Official reserve assets by country; verify country-level physical gold units and vintage coverage.
- [IMF COFER FAQ](https://data.imf.org/en/Datasets/COFER/Frequently-Asked-Questions) — Monetary gold excluded from COFER foreign currency reserves.

**Licensed:** Licensed executable gold/real yield market history. **Permissioned private:** Optional approved aggregate portfolio exposure. Do not commit datasets or private records.

**Proposed reusable stack:** numpy,statsmodels,pymc,polars. **Novelty versus archive:** COFER methodology project concerned foreign-currency allocation; this isolates monetary gold stock-flow valuation.

Research: [SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [EVALS](EVALS.md). AI: [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md).
