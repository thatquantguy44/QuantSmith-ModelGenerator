# Borrower-Initiated Return Batch Timing and Relending
**A03 · Securities finance · US and European equity lending · 95/100 · design only**
## Research question
Borrower returns release inventory irregularly; batch timing can make same-day relending infeasible. Decision hypothesis: Return-event hazard with cutoff-aware relending lowers realized inventory idle hours by 10% without treating unsettled returns as free stock.
## Mathematical specification
min_a E[Σ_t (c_i I_idle,t Δt + c_f F_t)] with I_idle,t settled free shares, c_i USD/share/hour, F_t failed relending shares, a approved reservations; a≤settled free shares, eligibility and cutoff constraints.
## Design
Data: loan_id, return_notice_time, actual_settlement_time, security, shares, relending demand, cutoffs. Availability: Predict on received return notice; only settlement confirmation permits new delivery; retain censored outstanding loans.
Baseline: Fixed expected return lag plus settled-only FIFO. Candidate: Competing-risk return completion survival and time-window assignment. Advanced: Semi-Markov discrete event simulation with demand scenarios.
Metrics: idle-share-hours, settlement SLA, net fee, failed deliveries. Go/no-go: ≥10% fewer idle-share-hours and no incremental failed delivery on matched replay.
Risk: Borrower return notices not guaranteed; competing recalls and endogenous demand.. Capacity: Pilot one market/eligible securities; include booking, messaging and fail costs.
Difficulty: Medium. Production feasibility: High conditional on event logs. Publication potential: Joint hazard and cutoff assignment.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $125k (development, data and maintenance); launch after 5 months; annual operating benefit net of direct incremental execution costs $130k, assumed from 2.6m eligible share-days × $0.05 net fee-equivalent per year. Gross 24-month benefit $205.8k; net ROI +64.7% = (benefit−cost)/cost. At 50% benefit realization ROI -17.7%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $78.9k.
## Sources and novelty
- [SEC N-PORT datasets](https://www.sec.gov/data-research/sec-markets-data/form-n-port-data-sets) — Publicly disseminated fund holdings; bulk releases quarterly, cannot establish individual loan-return clocks or owner-specific permissions. (page checked 2026-12-07; actual dataset coverage and rights not verified).
- [OFR repo release](https://www.financialresearch.gov/short-term-funding-monitor/datasets/repo/) — Aggregate cleared and tri-party series are generally delayed one and two days respectively, preliminary daily update at 3 PM; not executable quotes. (page checked 2026-12-07; actual dataset coverage and rights not verified).
Licensed: Licensed securities loan lifecycle and fee benchmark. Permissioned: Approved notice, settlement, demand and eligibility history (not in public repository).
Earlier recall stopping concerns owner exercise; here borrower-initiated returns and downstream reuse timing, not forward borrow reservation.
## Status
No data downloaded, implementation, empirical tests or realized economics. See [SPEC](SPEC.md), [EVALS](EVALS.md), [SOURCES](SOURCES.md), [AGENT](AGENT.md), [SKILL](SKILL.md), [PROMPT](PROMPT.md), [TOOLING](TOOLING.md), [WORKFLOW](WORKFLOW.md), [RUNTIME](RUNTIME.md), [PLAN](PLAN.md), [TASKS](TASKS.md), [ROADMAP](ROADMAP.md), [HANDOFF](HANDOFF.md).
