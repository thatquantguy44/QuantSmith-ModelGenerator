# Prospective Loan Transparency and Fee Dispersion Study
**A08 · Securities finance · US equity securities lending · 90/100 · design only**
## Research question
Dissemination may change price dispersion and participation, but the proposed public regime is not yet available. Decision hypothesis: After verified dissemination, matched-security fee dispersion falls at least 10% relative to unaffected controls without lower eligible participation.
## Mathematical specification
log(IQRfee_i,t+ε)=α_i+δ_t+β Treat_i×Post_t+γX_i,t; β ≤ log(0.9), IQR fee bps for comparable terms; participation secondary. Require stable pre-trends and common support.
## Design
Data: rule scope, actual dissemination timestamp, fee observations, term, security, volume and eligible participants. Availability: Freeze eligibility and outcome definition before actual event; public dissemination deferred beyond 24-month horizon under verified order; no pre-event results claimed.
Baseline: Matched pre-event fee-dispersion panel. Candidate: Prospective difference-in-differences with event-time effects. Advanced: Synthetic control and sensitivity to interference/anticipation.
Metrics: dispersion ratio, pre-trend test, coverage, participation. Go/no-go: BLOCKED empirical until actual release and ≥6 months comparable pre/post history; then ≥10% decline and noninferior participation.
Risk: Policy timing may change; spillovers and vendor coverage changes invalidate controls.. Capacity: Only pilot design and data readiness inside 24 months; no trading/fee uplift credited.
Difficulty: High. Production feasibility: Low empirical now; high design readiness. Publication potential: Pre-registered policy event study; not proof of novelty.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $90k (development, data and maintenance); launch after 24 months; annual operating benefit net of direct incremental execution costs $0k, assumed from $0 operating benefit before confirmed dissemination; design expense only. Gross 24-month benefit $0.0k; net ROI -100.0% = (benefit−cost)/cost. At 50% benefit realization ROI -100.0%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit not achievable within horizon.
## Sources and novelty
- [SEC Rule 10c-1a adoption (2023)](https://www.sec.gov/newsroom/press-releases/2023-220) — Original transparency framework; does not establish current availability. (page checked 2026-12-07; actual dataset coverage and rights not verified).
- [SEC exemptive order 34-104303, Dec 3 2025](https://www.sec.gov/rules-regulations/2025/12/order-granting-temporary-exemptive-relief-pursuant-sections-13f3-36a1-securities-exchange-act-1934) — Order postpones loan reporting to Sep 28 2028 and dissemination to Mar 29 2029; confirm any superseding order before event study. (page checked 2026-12-07; actual dataset coverage and rights not verified).
Licensed: Licensed pre-event lending quote/fee history. Permissioned: Permissioned matched loan participation panel if available (not in public repository).
Batch 14 fee selection correction and Batch 16 SFTR drift differ: prospective causal impact of new public price transparency.
## Status
No data downloaded, implementation, empirical tests or realized economics. See [SPEC](SPEC.md), [EVALS](EVALS.md), [SOURCES](SOURCES.md), [AGENT](AGENT.md), [SKILL](SKILL.md), [PROMPT](PROMPT.md), [TOOLING](TOOLING.md), [WORKFLOW](WORKFLOW.md), [RUNTIME](RUNTIME.md), [PLAN](PLAN.md), [TASKS](TASKS.md), [ROADMAP](ROADMAP.md), [HANDOFF](HANDOFF.md).
