# README — Fixed-Term Securities Loan Break-Fee Pricing
A — Securities finance | US and UK equity lending | ID 06
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

**06 · Fixed-Term Securities Loan Break-Fee Pricing** (A — Securities finance; US and UK equity lending; priority 92/100)

Problem: Negotiated break fees may misprice borrower early return rights on fixed-term loans. Decision/value: Quote term fee and authorized break premium versus open lending. H1: Option-adjusted break prices reduce holdout realized contribution forecast MAE 10%.

Formulation: V=E[∫_0^τ qf(t)dt + K(τ)1{τ<T}−C(τ)]; q=shares or dollar notional consistent with f, τ=return time, K=USD break fee, C=cost; τ limited by contract and T.

Data/time: signed term, break schedule, quote date, fee and return completion histories; estimate only from contracts available at quote. Baseline: fixed-term premium using historical mean life. Candidate: competing-risk survival with contract payoff. Advanced: joint fee and termination hazard with real-option valuation. Gate: ≥10% lower net contribution MAE; calibrated termination Brier. Risk: termination right, recall and borrower behavior endogenous. Difficulty/feasibility: high/medium. Publication direction: Contract optionality and endogenous term duration. Novelty: Unlike evergreen repo termination or borrower return scheduling, quote fixed-term break compensation.

Hypothetical 24-month total project expenditure $150k (engineering, data, maintenance); annual incremental benefit $120k net of direct implementation/execution frictions; launch delay 7 months. Driver: $400m average eligible term book × 3 bp annual net. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=+13.3%; at half benefit -43.3%; at zero benefit −100%; annual break-even $105.9k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.

Sources: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces); [SEC N-PORT data](https://www.sec.gov/data-research/sec-markets-data/form-n-port-data-sets). Licensed: term loan fee and borrow benchmark histories. Permissioned: authorized agreements and historical term loan returns. Tools (proposed): lifelines,pymc,numpy.

Navigate: [SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md) · [EVALS](EVALS.md).
