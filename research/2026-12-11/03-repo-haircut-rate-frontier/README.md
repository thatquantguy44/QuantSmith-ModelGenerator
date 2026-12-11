# Repo Haircut–Rate Joint Quote Frontier
**Category:** A — Securities finance · **Market:** US Treasury bilateral repo · **Priority:** 95/100 (editorial) · **Status:** proposal, implementation BLOCKED.

**Problem:** A low quoted rate can require expensive additional collateral; comparing only rates misranks competing offers.

**Hypothesis and decision:** Matched haircut-rate offers yield at least 5% lower all-in financing cost at identical exposure and minimum risk constraints.

**Mathematics:** min_j N r_j Δ + c N h_j/(1−h_j) Δ + f_j; N cash, r rate, c opportunity cost, h haircut fraction, f fees; 0≤h<1, eligibility and risk constraints.

**Data contract:** RFQ × simultaneous quote pair: cash, collateral value, haircut convention, executable rate, term, fees, risk terms.

**Availability and decision time:** Before quote expiry; only alternatives executable at identical decision time.

**Baseline:** Lowest eligible rate. **Candidate:** Cost-normalized Pareto frontier. **Advanced:** Hierarchical joint offer surface with constrained stochastic choice and uncertainty bounds.

**Evaluation and falsification:** Net cost per cash dollar, quote coverage; ≥5% improvement, no higher approved risk or legal violations.

**Risk and negative fixtures:** Negative haircut or alternative convention, expired quote, package/netting confounding; reject invalid conversion.

**Capacity, economic value and illustrative ROI:** Illustrative only: total 24-month project cost $140k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $120k after 6 months. Lever: $800m eligible average financed cash × 1.5bp annual savings net = $120k. Base ROI 28.6%, 50% benefit ROI -35.7%, zero benefit −100%; break-even annual benefit $93.3k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.

**Difficulty / production feasibility:** Medium-high; conditional on matched quote data. **Publication potential:** test Matched haircut-rate offers yield at least 5% lower all-in financing cost at identical exposure and minimum risk constraints. using reproducible synthetic or licensed evidence, report null outcomes; novelty not established by literature review.

**Public first:**
- [OFR non-centrally cleared bilateral repo collection](https://www.financialresearch.gov/data/collections/non-centrally-cleared-bilateral-repo-data/) — Reporting documentation and context; transaction-level regulatory collection is not an open microdataset.
- [OFR brief on non-centrally cleared repo, May 12 2023](https://www.financialresearch.gov/briefs/2023/05/12/why-is-so-much-repo-not-centrally-cleared/) — Pilot study provides background on haircuts, rates and clearing; not evidence of proposed policy performance.

**Licensed:** Executable multi-dealer quotes and collateral prices. **Permissioned private:** Approved RFQs and opportunity-cost/risk schedules. Do not commit datasets or private records.

**Proposed reusable stack:** numpy,scipy,cvxpy,polars. **Novelty versus archive:** Distinct from haircut hysteresis and cash/noncash loan frontier: simultaneous rate/haircut trade-off for fixed repo cash.

Research: [SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [EVALS](EVALS.md). AI: [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md).
