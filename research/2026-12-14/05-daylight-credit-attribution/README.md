# README — Daylight Overdraft Cost Attribution for SFT Settlement
A — Securities finance | US Fedwire-linked settlement | ID 05
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

**05 · Daylight Overdraft Cost Attribution for SFT Settlement** (A — Securities finance; US Fedwire-linked settlement; priority 93/100)

Problem: Gross settlement cash use does not measure marginal intraday overdraft cost. Decision/value: Assign scarce intraday credit costs to financing settlement obligations. H1: Path-aware marginal cost improves allocation reconciliation and lowers avoidable overdraft expense 5%.

Formulation: C=∫ r(t)[-B(t)-H(t)]^+dt; B=USD cash balance, H=eligible collateralized/free credit amount, r=USD per USD-time; apply approved cap and fee function; ΔC_i=C(all)-C(without i) as diagnostic not additive.

Data/time: timestamped payment and securities settlement cash flows, collateralized capacity, approved tariff; compute after events, optimize before next queue cutoff. Baseline: pro rata gross payment amount. Candidate: time-ordered path reconstruction and marginal counterfactual. Advanced: sampled Shapley allocation with event feasible scenarios. Gate: reconcile total cost within 1%; ≥5% reduction in simulated controllable fee. Risk: actual intraday pricing policy and legal eligibility not established by historical page. Difficulty/feasibility: medium-high/high synthetic. Publication direction: Marginal liquidity cost attribution. Novelty: Not queue buffer optimization or initial margin attribution: time-integrated overdraft tariff.

Hypothetical 24-month total project expenditure $120k (engineering, data, maintenance); annual incremental benefit $100k net of direct implementation/execution frictions; launch delay 5 months. Driver: $2m hypothetical annual controllable liquidity costs × 5%. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=+31.9%; at half benefit -34.0%; at zero benefit −100%; annual break-even $75.8k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.

Sources: [Federal Reserve Fedwire Securities assessment](https://www.federalreserve.gov/paymentsystems/fedsecs_compliance.htm). Licensed: current correspondent/credit tariffs and settlement data. Permissioned: approved intraday account cash and caps. Tools (proposed): numpy,polars,simpy.

Navigate: [SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md) · [EVALS](EVALS.md).
