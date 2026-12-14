# README — Exclusive Securities-Lending Mandate Bid Valuation
A — Securities finance | US and European fund lending | ID 09
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

**09 · Exclusive Securities-Lending Mandate Bid Valuation** (A — Securities finance; US and European fund lending; priority 89/100)

Problem: A guaranteed exclusivity payment can exceed uncertain feasible lending profit. Decision/value: Estimate risk-adjusted maximum bid for a defined exclusive mandate. H1: Downside-aware bid rules reduce loss-making mandates 10% at comparable participation.

Formulation: max_b p_win(b)·(E[R−K−b | win,b]−λES_95(b+K−R | win,b)); R/K/b=USD revenue, operating cost, guaranteed bid; p_win is bounded award probability estimated only from approved bid outcomes, not assumed known. Include no-bid with value zero; owner restrictions hard constraints; 0≤b≤risk budget. If competition is unidentified, report break-even bid bounds rather than an optimal bid.

Data/time: public fund reports, mandate terms, historical loan opportunity and revenue, guarantee/fees; bid clock prior to award. Baseline: trailing average revenue less flat buffer. Candidate: hierarchical cash-flow simulation. Advanced: distributionally robust bid cap under demand and recall shocks. Gate: ≥10% reduction in loss-making simulated awards; participation within 5pp. Risk: selection of won mandates and unknown competing bids. Difficulty/feasibility: high/medium. Publication direction: Risk-adjusted valuation of exclusive lending franchise. Novelty: Not owner fee-share mechanism: upfront guarantee/auction bid and downside.

Hypothetical 24-month total project expenditure $145k (engineering, data, maintenance); annual incremental benefit $100k net of direct implementation/execution frictions; launch delay 8 months. Driver: 20 prospective mandates × $5k annual net avoided overbid. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=-8.0%; at half benefit -54.0%; at zero benefit −100%; annual break-even $108.8k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.

Sources: [SEC N-PORT data](https://www.sec.gov/data-research/sec-markets-data/form-n-port-data-sets); [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces). Licensed: historical aggregate lending fee and demand benchmarks. Permissioned: approved historical bids and mandate terms. Tools (proposed): pymc,numpy,scipy.

Navigate: [SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md) · [EVALS](EVALS.md).
