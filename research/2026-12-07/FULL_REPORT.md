# Batch 21 — full research report
All hypotheses are proposed, not measured. Numerical targets, costs and benefits are illustrative assumptions. No private or licensed data included.

## SFT Netting-Opinion Expiry and Exposure Bounds
**A01 · Securities finance · US / Canada / cross-border · 97/100 · design only**
## Research question
Net exposure can be understated when a legal opinion expires or entity scope changes while positions remain open. Decision hypothesis: A versioned legal-scope engine detects all seeded unsupported offsets and cuts adjudicated false escalations by 20% versus static netting flags.
## Mathematical specification
For scenario s, E_s=Σ_g max(Σ_{i∈g(s)} v_i,0); v_i is signed collateral-adjusted replacement value in USD, g(s) is a counsel-approved netting partition. Report [min_s E_s,max_s E_s]; unknown opinions force singleton treatment; no netting across entities without approval.
## Design
Data: agreement_version, jurisdiction, entity, opinion_effective/expiry, product_scope, signed_exposure_usd, approval_id. Availability: Before every limit check, only signed opinions received by t; never backfill a subsequently approved opinion.
Baseline: Static counterparty netting flag. Candidate: Bitemporal scope evaluator with conservative scenario partitions. Advanced: SMT-backed satisfiability and robust exposure bounds.
Metrics: unsupported-offset recall, false escalation rate, exposure bound width. Go/no-go: 100% seeded invalid offsets caught; ≥20% fewer false escalations on adjudicated holdout; zero unauthorized netting.
Risk: Legal opinions are not interchangeable across jurisdictions; labels require counsel.. Capacity: Synthetic 10k trades/500 sets; cap reviewer queue; no automatic capital recognition.
Difficulty: Medium. Production feasibility: High synthetic; legal approval essential. Publication potential: Formal risk-bound method and audit reproducibility.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $110k (development, data and maintenance); launch after 4 months; annual operating benefit net of direct incremental execution costs $120k, assumed from 600 reviewer hours × $150 plus $30k avoided rework per year, illustrative. Gross 24-month benefit $200.0k; net ROI +81.8% = (benefit−cost)/cost. At 50% benefit realization ROI -9.1%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $66.0k.
## Sources and novelty
- [BIS CRE50 counterparty credit risk terminology](https://www.bis.org/committees/bcbs/basel-framework/standard/cre/50/inforce/2019-12-15/published/2024-07-05) — Defines netting sets by legally enforceable arrangements; local applicability requires counsel. (page checked 2026-12-07; actual dataset coverage and rights not verified).
- [OSFI 2026 credit risk standard](https://www.osfi-bsif.gc.ca/en/guidance/guidance-library/capital-adequacy-requirements-car-2026-chapter-4-credit-risk-standardized-approach) — Jurisdiction-specific example of SFT netting conditions; not a global legal opinion. (page checked 2026-12-07; actual dataset coverage and rights not verified).
Licensed: Licensed reference data only if needed; no legal opinion substitutes. Permissioned: Counsel-approved opinion metadata and SFT exposures (not in public repository).
Batch 20 legal-parent limits aggregate group concentration; this tests legal partition validity, not ownership or trade compression.
## Status
No data downloaded, implementation, empirical tests or realized economics. See [SPEC](01-netting-opinion-expiry/SPEC.md), [EVALS](01-netting-opinion-expiry/EVALS.md), [SOURCES](01-netting-opinion-expiry/SOURCES.md), [AGENT](01-netting-opinion-expiry/AGENT.md), [SKILL](01-netting-opinion-expiry/SKILL.md), [PROMPT](01-netting-opinion-expiry/PROMPT.md), [TOOLING](01-netting-opinion-expiry/TOOLING.md), [WORKFLOW](01-netting-opinion-expiry/WORKFLOW.md), [RUNTIME](01-netting-opinion-expiry/RUNTIME.md), [PLAN](01-netting-opinion-expiry/PLAN.md), [TASKS](01-netting-opinion-expiry/TASKS.md), [ROADMAP](01-netting-opinion-expiry/ROADMAP.md), [HANDOFF](01-netting-opinion-expiry/HANDOFF.md).

---

## Treasury Futures Margin Shock to Repo Demand
**A02 · Securities finance · US Treasury futures and repo · 96/100 · design only**
## Research question
Variation margin on leveraged Treasury hedges may induce funding demand separately from price or issuance shocks. Decision hypothesis: Lag-safe futures-margin proxies improve five-day funding-volume tail forecasts by 10% over repo-only history.
## Mathematical specification
Qτ(V_{t+5}|X_t)=aτ+bτ M_t+cτ Z_t; M_t=Σ_k max(0,-q_k ΔF_k m_k), q_k signed futures positions, m_k dollar multiplier, V future repo volume USD. q from last released aggregate; proxy not trader-level VM.
## Design
Data: contract, signed category position, futures settlement price, multiplier, rate/volume vintage, issuance controls. Availability: Weekly COT after actual Friday publication; settlement and OFR releases after their published timestamps; forecast next five sessions.
Baseline: Historical repo volume and rate lags. Candidate: Quantile regression using signed margin shock proxies. Advanced: State-space latent leverage with regime-dependent impulse responses.
Metrics: pinball loss, exceedance calibration, alert precision. Go/no-go: ≥10% lower holdout 90th-percentile pinball loss at comparable coverage; robust excluding 2020.
Risk: COT categories do not identify basis trades; reverse causality and double counting.. Capacity: Weekly risk alerts first; no inferred actionable CUSIP quote; licensed settlement history for sizing.
Difficulty: Medium-high. Production feasibility: High monitoring; medium causal identification. Publication potential: Cross-market transmission and forecast calibration.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $145k (development, data and maintenance); launch after 6 months; annual operating benefit net of direct incremental execution costs $110k, assumed from 550 risk-review hours × $160 plus $22k avoided investigation per year. Gross 24-month benefit $165.0k; net ROI +13.8% = (benefit−cost)/cost. At 50% benefit realization ROI -43.1%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $96.7k.
## Sources and novelty
- [OFR repo release](https://www.financialresearch.gov/short-term-funding-monitor/datasets/repo/) — Aggregate cleared and tri-party series are generally delayed one and two days respectively, preliminary daily update at 3 PM; not executable quotes. (page checked 2026-12-07; actual dataset coverage and rights not verified).
- [CFTC COT historical reports](https://www.cftc.gov/MarketReports/CommitmentsofTraders/index.htm) — Tuesday positions generally released Friday; categories are not strategy labels. (page checked 2026-12-07; actual dataset coverage and rights not verified).
- [Barth and Kahn, Hedge Funds and the Treasury Cash-Futures Disconnect (2021)](https://www.financialresearch.gov/working-papers/2021/04/01/hedge-funds-and-the-treasury-cash-futures-disconnect/) — Research on basis trade repo rollover and futures margin risk; proposed forecasting test is separate. (page checked 2026-12-07; actual dataset coverage and rights not verified).
Licensed: Futures settlements/margin schedules and executable repo quotes. Permissioned: Approved aggregate funding and margin history for causal validation (not in public repository).
Batch 20 hedge-fund concentration bounds and Batch 14 dealer absorption differ: this isolates margin cash-flow shocks and subsequent funding demand.
## Status
No data downloaded, implementation, empirical tests or realized economics. See [SPEC](02-futures-margin-repo-demand/SPEC.md), [EVALS](02-futures-margin-repo-demand/EVALS.md), [SOURCES](02-futures-margin-repo-demand/SOURCES.md), [AGENT](02-futures-margin-repo-demand/AGENT.md), [SKILL](02-futures-margin-repo-demand/SKILL.md), [PROMPT](02-futures-margin-repo-demand/PROMPT.md), [TOOLING](02-futures-margin-repo-demand/TOOLING.md), [WORKFLOW](02-futures-margin-repo-demand/WORKFLOW.md), [RUNTIME](02-futures-margin-repo-demand/RUNTIME.md), [PLAN](02-futures-margin-repo-demand/PLAN.md), [TASKS](02-futures-margin-repo-demand/TASKS.md), [ROADMAP](02-futures-margin-repo-demand/ROADMAP.md), [HANDOFF](02-futures-margin-repo-demand/HANDOFF.md).

---

## Borrower-Initiated Return Batch Timing and Relending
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
No data downloaded, implementation, empirical tests or realized economics. See [SPEC](03-borrower-return-batching/SPEC.md), [EVALS](03-borrower-return-batching/EVALS.md), [SOURCES](03-borrower-return-batching/SOURCES.md), [AGENT](03-borrower-return-batching/AGENT.md), [SKILL](03-borrower-return-batching/SKILL.md), [PROMPT](03-borrower-return-batching/PROMPT.md), [TOOLING](03-borrower-return-batching/TOOLING.md), [WORKFLOW](03-borrower-return-batching/WORKFLOW.md), [RUNTIME](03-borrower-return-batching/RUNTIME.md), [PLAN](03-borrower-return-batching/PLAN.md), [TASKS](03-borrower-return-batching/TASKS.md), [ROADMAP](03-borrower-return-batching/ROADMAP.md), [HANDOFF](03-borrower-return-batching/HANDOFF.md).

---

## Cash Equity versus Total-Return Swap Financing Frontier
**A04 · Securities finance · US and UK institutional equity financing · 94/100 · design only**
## Research question
Physical and synthetic long exposures differ in financing spread, margin, dividends and counterparty limits. Decision hypothesis: A matched cash/TRS cost frontier reduces realized all-in holding cost by 5% for legally comparable exposures.
## Mathematical specification
min_x Σ_j x_j(carry_j+margin_cost_j+tax_j+execution_j)+λ ES95(L(x)); x_j USD exposure allocation; Σ x_j=N, 0≤x_j≤eligible capacity_j, matched delta/dividend exposure and approved counterparties.
## Design
Data: spot quotes, swap financing spread, dividend terms, reset dates, initial/variation margin, legal/tax treatment. Availability: Use executable quotes before decision; terms effective and received at t; never use realized dividends as expectations.
Baseline: Physical cash financing benchmark under same exposure. Candidate: Constrained scenario cost frontier. Advanced: Distributionally robust allocation including basis, tax and closeout scenarios.
Metrics: net annualized cost bps, hedge error, margin ES, feasible capacity. Go/no-go: ≥5% cost reduction at matched exposure; no worse stress ES or eligibility breaches.
Risk: Public swap prints omit negotiated economics; tax/legal equivalence not assumed.. Capacity: Limit pilot to authorized matched products; include unwind and collateral funding; no live trading.
Difficulty: High. Production feasibility: Medium after quote/terms access. Publication potential: Financing frontier with counterparty and basis constraints.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $180k (development, data and maintenance); launch after 8 months; annual operating benefit net of direct incremental execution costs $150k, assumed from $300m equivalent exposure × 5 bps annual net savings. Gross 24-month benefit $200.0k; net ROI +11.1% = (benefit−cost)/cost. At 50% benefit realization ROI -44.4%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $135.0k.
## Sources and novelty
- [SEC security-based swap repositories](https://www.sec.gov/about/divisions-offices/division-trading-markets/security-based-swap-markets/security-based-swap-data-repositories) — Public dissemination framework, not proof of full executable financing terms. (page checked 2026-12-07; actual dataset coverage and rights not verified).
- [BIS CRE50 counterparty credit risk terminology](https://www.bis.org/committees/bcbs/basel-framework/standard/cre/50/inforce/2019-12-15/published/2024-07-05) — Defines netting sets by legally enforceable arrangements; local applicability requires counsel. (page checked 2026-12-07; actual dataset coverage and rights not verified).
Licensed: Licensed executable TRS and equity pricing. Permissioned: Approved financing terms, eligibility and costs (not in public repository).
Batch 13 options parity estimates synthetic borrow; here long cash versus TRS contractual financing allocation.
## Status
No data downloaded, implementation, empirical tests or realized economics. See [SPEC](04-swap-cash-financing-frontier/SPEC.md), [EVALS](04-swap-cash-financing-frontier/EVALS.md), [SOURCES](04-swap-cash-financing-frontier/SOURCES.md), [AGENT](04-swap-cash-financing-frontier/AGENT.md), [SKILL](04-swap-cash-financing-frontier/SKILL.md), [PROMPT](04-swap-cash-financing-frontier/PROMPT.md), [TOOLING](04-swap-cash-financing-frontier/TOOLING.md), [WORKFLOW](04-swap-cash-financing-frontier/WORKFLOW.md), [RUNTIME](04-swap-cash-financing-frontier/RUNTIME.md), [PLAN](04-swap-cash-financing-frontier/PLAN.md), [TASKS](04-swap-cash-financing-frontier/TASKS.md), [ROADMAP](04-swap-cash-financing-frontier/ROADMAP.md), [HANDOFF](04-swap-cash-financing-frontier/HANDOFF.md).

---

## Beneficial-Owner Lending Mandate Effective-Date Drift
**A05 · Securities finance · Global agent securities lending · 93/100 · design only**
## Research question
Signed mandate amendments may change whether already-open or new loans remain permitted, and operations may apply the wrong version. Decision hypothesis: Event-sourced authorization replay catches all seeded grandfathering/expiry violations and reduces manual false flags by 25%.
## Mathematical specification
A(l,t)=AND_k r_k(l,version(t),status_l); r_k Boolean signed mandate rule, A authorization; unknown→review, not permit. Existing loans distinguish grandfathered vs immediate prohibition; no automatic recalls.
## Design
Data: mandate version, signed/received/effective timestamps, rule scope, grandfather flag, loan origination and status. Availability: Evaluate at origination and every effective rule transition using only received signed versions; future effective amendments are not retroactive.
Baseline: Latest mandate snapshot applied to all loans. Candidate: Bitemporal rules and transition replay. Advanced: SMT counterexample generation and differential policy testing.
Metrics: seeded violation recall, false flags, rule provenance completeness. Go/no-go: 100% seeded unauthorized cases detected; ≥25% fewer false flags; every decision cites rule version.
Risk: Text is not legal approval; missing grandfather clause means escalation.. Capacity: Pilot synthetic mandates and read-only reports; reviewer throughput capped; counsel confirms mappings.
Difficulty: Medium. Production feasibility: High synthetic; medium actual approval. Publication potential: Temporal compliance verification.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $100k (development, data and maintenance); launch after 4 months; annual operating benefit net of direct incremental execution costs $105k, assumed from 500 review hours × $150 plus $30k annual rework reduction. Gross 24-month benefit $175.0k; net ROI +75.0% = (benefit−cost)/cost. At 50% benefit realization ROI -12.5%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $60.0k.
## Sources and novelty
- [SEC N-PORT datasets](https://www.sec.gov/data-research/sec-markets-data/form-n-port-data-sets) — Publicly disseminated fund holdings; bulk releases quarterly, cannot establish individual loan-return clocks or owner-specific permissions. (page checked 2026-12-07; actual dataset coverage and rights not verified).
- [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Submissions and XBRL APIs; use actual accession/publication and original document rather than revised facts. (page checked 2026-12-07; actual dataset coverage and rights not verified).
Licensed: Licensed issuer classifications if required. Permissioned: Authorized signed owner mandates and loan events (not in public repository).
Batch 14 eligibility clause compiler creates collateral constraints; this validates temporal lending authorization across existing/new loans.
## Status
No data downloaded, implementation, empirical tests or realized economics. See [SPEC](05-owner-mandate-effective-drift/SPEC.md), [EVALS](05-owner-mandate-effective-drift/EVALS.md), [SOURCES](05-owner-mandate-effective-drift/SOURCES.md), [AGENT](05-owner-mandate-effective-drift/AGENT.md), [SKILL](05-owner-mandate-effective-drift/SKILL.md), [PROMPT](05-owner-mandate-effective-drift/PROMPT.md), [TOOLING](05-owner-mandate-effective-drift/TOOLING.md), [WORKFLOW](05-owner-mandate-effective-drift/WORKFLOW.md), [RUNTIME](05-owner-mandate-effective-drift/RUNTIME.md), [PLAN](05-owner-mandate-effective-drift/PLAN.md), [TASKS](05-owner-mandate-effective-drift/TASKS.md), [ROADMAP](05-owner-mandate-effective-drift/ROADMAP.md), [HANDOFF](05-owner-mandate-effective-drift/HANDOFF.md).

---

## Treasury Cash–Futures Cross-Margin Offset Decay
**A06 · Securities finance · US eligible CME–FICC accounts · 92/100 · design only**
## Research question
Margin offsets can change as futures roll, basis widens or hedge DV01 drifts; today's margin saving can vanish under stress. Decision hypothesis: Stress-aware offset monitoring reduces projected peak collateral shortfall by 10% versus fixed offset percentages at equal hedge exposure.
## Mathematical specification
ΔIM_s=IMcash_s+IMfut_s−IMjoint_s in USD; choose hedge h to min E[funding(IMjoint)]+λ ES95(shortfall); |DV01cash+h DV01fut|≤ε, approved accounts/limits only.
## Design
Data: positions, DV01, contract expiry, margin estimates by scenario, eligible account/version, liquidity buffers. Availability: Only published method and authorized calculator snapshots available at decision; stress before roll, not hindsight parameters.
Baseline: Static offset haircut and DV01 hedge. Candidate: Scenario offset decay surface and constrained hedge. Advanced: Robust multi-period roll/hedge optimization.
Metrics: peak shortfall ES, margin prediction error, residual DV01. Go/no-go: ≥10% lower peak shortfall ES with same DV01 tolerance and no eligibility violation.
Risk: Actual CCP algorithms/account approvals are not public; estimates cannot certify margin.. Capacity: Read-only shadow estimator; model risk and member access gate; include roll spreads.
Difficulty: High. Production feasibility: Medium; depends on member estimates. Publication potential: Dynamic margin offset sensitivity.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $175k (development, data and maintenance); launch after 8 months; annual operating benefit net of direct incremental execution costs $130k, assumed from $100m eligible liquidity buffer × 13 bps annual net funding saving. Gross 24-month benefit $173.3k; net ROI -1.0% = (benefit−cost)/cost. At 50% benefit realization ROI -50.5%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $131.3k.
## Sources and novelty
- [DTCC CME–FICC cross-margining](https://www.dtcc.com/products-and-services/clearing-settlement-services/fixed-income-clearing-corporation-ficc/government-securities-division-gsd/cme-ficc-cross-margining-program) — Describes eligible Treasury/futures offsets and end-user launch April 2026; actual access and model inputs require approval. (page checked 2026-12-07; actual dataset coverage and rights not verified).
- [OFR repo release](https://www.financialresearch.gov/short-term-funding-monitor/datasets/repo/) — Aggregate cleared and tri-party series are generally delayed one and two days respectively, preliminary daily update at 3 PM; not executable quotes. (page checked 2026-12-07; actual dataset coverage and rights not verified).
Licensed: Licensed Treasury/futures prices and margin estimates. Permissioned: Approved clearing member calculator outputs, hedge and margin histories (not in public repository).
Batch 14 clearing access/duplicate margin and Batch 18 attribution differ: time-varying cross-product offset erosion under roll stress.
## Status
No data downloaded, implementation, empirical tests or realized economics. See [SPEC](06-cross-margin-offset-decay/SPEC.md), [EVALS](06-cross-margin-offset-decay/EVALS.md), [SOURCES](06-cross-margin-offset-decay/SOURCES.md), [AGENT](06-cross-margin-offset-decay/AGENT.md), [SKILL](06-cross-margin-offset-decay/SKILL.md), [PROMPT](06-cross-margin-offset-decay/PROMPT.md), [TOOLING](06-cross-margin-offset-decay/TOOLING.md), [WORKFLOW](06-cross-margin-offset-decay/WORKFLOW.md), [RUNTIME](06-cross-margin-offset-decay/RUNTIME.md), [PLAN](06-cross-margin-offset-decay/PLAN.md), [TASKS](06-cross-margin-offset-decay/TASKS.md), [ROADMAP](06-cross-margin-offset-decay/ROADMAP.md), [HANDOFF](06-cross-margin-offset-decay/HANDOFF.md).

---

## Standing Settlement Instruction Version-Change Risk Gate
**A07 · Securities finance · US / Europe cross-border financing · 91/100 · design only**
## Research question
Settlement instructions changed between trade capture and release can create mismatched or misdirected obligations. Decision hypothesis: Version comparison and verified-source gating catches 100% of seeded unauthorized instruction changes with 25% fewer benign escalations.
## Mathematical specification
risk(x)=Σ_j w_j 1[field_j differs]+w_s 1[signature/version invalid]; approve only if trusted source, effective version, four-eyes approval and independent confirmation; risk is triage only.
## Design
Data: synthetic SSI key, market, account token, version, effective/received time, approval proof, settlement release status. Availability: Compare authenticated records at release time; no backdating verification; retain old and new versions.
Baseline: Latest SSI lookup plus manual comparison. Candidate: Bitemporal field diff and approval state machine. Advanced: Graph consistency and calibrated anomaly triage.
Metrics: seeded recall, benign false escalations, review latency. Go/no-go: 100% seeded unapproved changes blocked in fixtures; ≥25% fewer benign escalations; no release action.
Risk: Never expose account identifiers or assume anomaly score establishes fraud.. Capacity: Synthetic tokenized SSI fixtures only; read-only 10k checks/day target; human approves.
Difficulty: Medium. Production feasibility: High synthetic, medium integration. Publication potential: Evidence-preserving master-data controls.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $95k (development, data and maintenance); launch after 4 months; annual operating benefit net of direct incremental execution costs $110k, assumed from 600 exception-review hours × $150 plus $20k annual rework. Gross 24-month benefit $183.3k; net ROI +93.0% = (benefit−cost)/cost. At 50% benefit realization ROI -3.5%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $57.0k.
## Sources and novelty
- [DTCC ALERT](https://www.dtcc.com/products-and-services/trade-processing-solutions/alert) — SSI management documentation; live SSI database not free research data. (page checked 2026-12-07; actual dataset coverage and rights not verified).
Licensed: Licensed SSI reference feed if authorized. Permissioned: Approved redacted instruction and approval audit trail (not in public repository).
Earlier identity reconciler and cancel/replace replay concern trades; this targets settlement master-data version change and approval.
## Status
No data downloaded, implementation, empirical tests or realized economics. See [SPEC](07-ssi-version-change-risk/SPEC.md), [EVALS](07-ssi-version-change-risk/EVALS.md), [SOURCES](07-ssi-version-change-risk/SOURCES.md), [AGENT](07-ssi-version-change-risk/AGENT.md), [SKILL](07-ssi-version-change-risk/SKILL.md), [PROMPT](07-ssi-version-change-risk/PROMPT.md), [TOOLING](07-ssi-version-change-risk/TOOLING.md), [WORKFLOW](07-ssi-version-change-risk/WORKFLOW.md), [RUNTIME](07-ssi-version-change-risk/RUNTIME.md), [PLAN](07-ssi-version-change-risk/PLAN.md), [TASKS](07-ssi-version-change-risk/TASKS.md), [ROADMAP](07-ssi-version-change-risk/ROADMAP.md), [HANDOFF](07-ssi-version-change-risk/HANDOFF.md).

---

## Prospective Loan Transparency and Fee Dispersion Study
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
No data downloaded, implementation, empirical tests or realized economics. See [SPEC](08-loan-transparency-event-study/SPEC.md), [EVALS](08-loan-transparency-event-study/EVALS.md), [SOURCES](08-loan-transparency-event-study/SOURCES.md), [AGENT](08-loan-transparency-event-study/AGENT.md), [SKILL](08-loan-transparency-event-study/SKILL.md), [PROMPT](08-loan-transparency-event-study/PROMPT.md), [TOOLING](08-loan-transparency-event-study/TOOLING.md), [WORKFLOW](08-loan-transparency-event-study/WORKFLOW.md), [RUNTIME](08-loan-transparency-event-study/RUNTIME.md), [PLAN](08-loan-transparency-event-study/PLAN.md), [TASKS](08-loan-transparency-event-study/TASKS.md), [ROADMAP](08-loan-transparency-event-study/ROADMAP.md), [HANDOFF](08-loan-transparency-event-study/HANDOFF.md).

---

## DvP Settlement Gridlock Cycle Feasibility
**A09 · Securities finance · US / European securities settlement · 89/100 · design only**
## Research question
Cash and securities dependencies may form cycles that cannot settle individually despite feasible atomic multilateral execution where supported. Decision hypothesis: A permitted atomic-cycle scheduler lowers peak prefunded cash by 10% versus FIFO without increasing late obligations.
## Mathematical specification
min_x max_t Σ_p prefund_p,t + λ Σ_e delay_e; x_e∈{0,1}; each participant cash/securities balances nonnegative before/after atomic batch, deadlines and platform atomicity required.
## Design
Data: obligation edge, cash USD, security ID, shares, deadlines, balances, platform capability, legal netting permission. Availability: At settlement decision use confirmed balances and currently accepted instructions; atomic cycles only when platform explicitly supports them.
Baseline: FIFO with cash prefunding. Candidate: MILP cycle selection with cash and security conservation. Advanced: Rolling horizon decomposition plus adversarial arrival stress.
Metrics: peak prefund, weighted lateness, throughput, invariant violations. Go/no-go: ≥10% lower peak cash with zero additional missed deadlines or conservation violations.
Risk: Payment-system research cannot establish legal DvP batch support; no unilateral netting.. Capacity: Simulated 100–1000 legs; complexity limits and FIFO fallback; no live settlement.
Difficulty: High. Production feasibility: Medium; atomicity approval critical. Publication potential: DvP extension of liquidity-saving optimization.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $160k (development, data and maintenance); launch after 8 months; annual operating benefit net of direct incremental execution costs $115k, assumed from $50m peak eligible cash × 23 bps annual net opportunity cost. Gross 24-month benefit $153.3k; net ROI -4.2% = (benefit−cost)/cost. At 50% benefit realization ROI -52.1%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $120.0k.
## Sources and novelty
- [Garratt et al., Auction-based liquidity saving mechanisms (2025)](https://www.bis.org/publications/working-paper-1318-auction-based-liquidity-saving-mechanisms) — Payment-system liquidity-saving mechanism research; DvP securities experiment here is separate. (page checked 2026-12-07; actual dataset coverage and rights not verified).
- [Garratt, Lu and Tian, How Banks Create Gridlock to Save Liquidity (2023)](https://www.bankofcanada.ca/2023/05/staff-working-paper-2023-26/) — Payment-gridlock empirical work; no implication that arbitrary securities settlement cycles can be netted. (page checked 2026-12-07; actual dataset coverage and rights not verified).
Licensed: Licensed settlement platform rule/reference data. Permissioned: Approved obligation and liquidity event replay (not in public repository).
Batch 13 contagion tracks failures and Batch 15 compression preserves cash flows; this selects feasible atomic liquidity-saving cycles.
## Status
No data downloaded, implementation, empirical tests or realized economics. See [SPEC](09-dvp-gridlock-cycle/SPEC.md), [EVALS](09-dvp-gridlock-cycle/EVALS.md), [SOURCES](09-dvp-gridlock-cycle/SOURCES.md), [AGENT](09-dvp-gridlock-cycle/AGENT.md), [SKILL](09-dvp-gridlock-cycle/SKILL.md), [PROMPT](09-dvp-gridlock-cycle/PROMPT.md), [TOOLING](09-dvp-gridlock-cycle/TOOLING.md), [WORKFLOW](09-dvp-gridlock-cycle/WORKFLOW.md), [RUNTIME](09-dvp-gridlock-cycle/RUNTIME.md), [PLAN](09-dvp-gridlock-cycle/PLAN.md), [TASKS](09-dvp-gridlock-cycle/TASKS.md), [ROADMAP](09-dvp-gridlock-cycle/ROADMAP.md), [HANDOFF](09-dvp-gridlock-cycle/HANDOFF.md).

---

## Counterparty Credit-Line Capacity Allocation under Loan Demand
**A10 · Securities finance · Global institutional securities lending · 88/100 · design only**
## Research question
High-fee transactions can consume scarce approved credit capacity and crowd out better risk-adjusted opportunities. Decision hypothesis: A credit-line shadow-price allocation increases realized net fee contribution by 5% at fixed approved exposure limits.
## Mathematical specification
max_x Σ_i (f_i−c_i)x_i; x_i eligible USD notional, f_i,c_i annualized margin/cost; Σ_i a_ci x_i≤L_c for approved stressed credit consumption a_ci; inventory caps and contractual minimums; no limit relaxation.
## Design
Data: loan request, available inventory, fee, stressed marginal exposure coefficient, approved line and usage, response outcome. Availability: At request arrival only approved current limits and observed quote; include rejects, cancellations and future-demand uncertainty.
Baseline: Highest net fee per security then hard credit cap. Candidate: Constrained LP/MILP with dual credit shadow prices. Advanced: Stochastic lookahead with robust line usage and acceptance probabilities.
Metrics: net contribution USD, credit usage, fill rate, opportunity regret. Go/no-go: ≥5% higher cost-adjusted contribution with zero incremental limit breaches; noninferior fill rate.
Risk: Marginal exposure not always additive; conservative approved approximation then exact check.. Capacity: One approved counterparty cohort; capacity bounded by limits/stock; include capital, lost fills and relationship costs.
Difficulty: High. Production feasibility: Medium-high conditional on approved risk inputs. Publication potential: Credit-resource opportunity-cost formulation.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $150k (development, data and maintenance); launch after 6 months; annual operating benefit net of direct incremental execution costs $125k, assumed from $250m eligible annualized equivalent notional × 5 bps net contribution. Gross 24-month benefit $187.5k; net ROI +25.0% = (benefit−cost)/cost. At 50% benefit realization ROI -37.5%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $100.0k.
## Sources and novelty
- [BIS CRE50 counterparty credit risk terminology](https://www.bis.org/committees/bcbs/basel-framework/standard/cre/50/inforce/2019-12-15/published/2024-07-05) — Defines netting sets by legally enforceable arrangements; local applicability requires counsel. (page checked 2026-12-07; actual dataset coverage and rights not verified).
- [OSFI 2026 credit risk standard](https://www.osfi-bsif.gc.ca/en/guidance/guidance-library/capital-adequacy-requirements-car-2026-chapter-4-credit-risk-standardized-approach) — Jurisdiction-specific example of SFT netting conditions; not a global legal opinion. (page checked 2026-12-07; actual dataset coverage and rights not verified).
Licensed: Licensed lending fees and stress reference data. Permissioned: Approved credit limits/exposure and request histories (not in public repository).
Batch 13 auction scarcity allocates shares; here scarce resource is approved credit-line consumption, not changing auction pricing or limits.
## Status
No data downloaded, implementation, empirical tests or realized economics. See [SPEC](10-credit-line-capacity-shadow/SPEC.md), [EVALS](10-credit-line-capacity-shadow/EVALS.md), [SOURCES](10-credit-line-capacity-shadow/SOURCES.md), [AGENT](10-credit-line-capacity-shadow/AGENT.md), [SKILL](10-credit-line-capacity-shadow/SKILL.md), [PROMPT](10-credit-line-capacity-shadow/PROMPT.md), [TOOLING](10-credit-line-capacity-shadow/TOOLING.md), [WORKFLOW](10-credit-line-capacity-shadow/WORKFLOW.md), [RUNTIME](10-credit-line-capacity-shadow/RUNTIME.md), [PLAN](10-credit-line-capacity-shadow/PLAN.md), [TASKS](10-credit-line-capacity-shadow/TASKS.md), [ROADMAP](10-credit-line-capacity-shadow/ROADMAP.md), [HANDOFF](10-credit-line-capacity-shadow/HANDOFF.md).

---

## Euro-Area Signed Wage Agreement Coverage and Services Inflation
**B11 · Domestic/global quantitative markets · Euro area, country panels · 97/100 · design only**
## Research question
Forward wage tracker signals have uneven coverage and can mislead services-inflation forecasts. Decision hypothesis: Coverage-weighted signed-wage signals improve six-month services inflation MAE by 10% over autoregression and lagged wages.
## Mathematical specification
π_c,t+h=α_c+ρπ_c,t+β w_c,t(h)·κ_c,t(h)+γZ_c,t+ε; π annualized services inflation, w signed negotiated wage growth, κ employee coverage [0,1], h=6 months; compare unweighted wage model.
## Design
Data: wage tracker release vintage, coverage, smoothed/unsmoothed wages, HICP flash/final, productivity, country. Availability: After tracker public release, forecast future HICP; separate flash/final and freeze vintage; horizon coverage not realized wage data.
Baseline: AR services inflation plus lagged wages. Candidate: Coverage-weighted hierarchical distributed lag. Advanced: Measurement-error state-space model with partial pooling.
Metrics: MAE pp, interval coverage, country holdout stability. Go/no-go: ≥10% lower MAE vs both baselines; ≥80% empirical coverage for 90% interval; no one-country dependence.
Risk: Coverage endogeneity, overlapping wage horizons and energy/tax effects.. Capacity: Monthly risk nowcast first; trading requires executable rates costs and policy approval.
Difficulty: Medium. Production feasibility: High monitoring; medium pricing. Publication potential: Measurement-error macro forecasting.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $120k (development, data and maintenance); launch after 5 months; annual operating benefit net of direct incremental execution costs $110k, assumed from 550 analyst hours × $160 plus $22k avoided research duplication. Gross 24-month benefit $174.2k; net ROI +45.1% = (benefit−cost)/cost. At 50% benefit realization ROI -27.4%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $75.8k.
## Sources and novelty
- [ECB wage tracker Nov 4 2026](https://www.ecb.europa.eu/press/pr/date/2026/html/ecb.pr261104~caf181d7ac.cs.html) — Forward-looking signed agreements with declining coverage at longer horizons; not a realized wage forecast. (page checked 2026-12-07; actual dataset coverage and rights not verified).
- [Eurostat HICP release information](https://ec.europa.eu/eurostat/web/hicp/information-data) — Flash and final monthly releases differ; retain publication times and revisions. (page checked 2026-12-07; actual dataset coverage and rights not verified).
Licensed: Licensed consensus expectations and rates instruments for P&L. Permissioned: Approved macro risk exposures for shadow monitoring (not in public repository).
Batch 17 India food CPI and Batch 19 Japan wages JGB differ: euro services inflation conditional on negotiated coverage.
## Status
No data downloaded, implementation, empirical tests or realized economics. See [SPEC](11-wage-services-inflation/SPEC.md), [EVALS](11-wage-services-inflation/EVALS.md), [SOURCES](11-wage-services-inflation/SOURCES.md), [AGENT](11-wage-services-inflation/AGENT.md), [SKILL](11-wage-services-inflation/SKILL.md), [PROMPT](11-wage-services-inflation/PROMPT.md), [TOOLING](11-wage-services-inflation/TOOLING.md), [WORKFLOW](11-wage-services-inflation/WORKFLOW.md), [RUNTIME](11-wage-services-inflation/RUNTIME.md), [PLAN](11-wage-services-inflation/PLAN.md), [TASKS](11-wage-services-inflation/TASKS.md), [ROADMAP](11-wage-services-inflation/ROADMAP.md), [HANDOFF](11-wage-services-inflation/HANDOFF.md).

---

## Korean Semiconductor Export Unit-Value versus Volume Cycle
**B12 · Domestic/global quantitative markets · South Korea / Asia semiconductor equities · 96/100 · design only**
## Research question
Export dollar values mix price, volume and product composition, obscuring earnings-cycle signals. Decision hypothesis: Fixed-mix quantity and unit-value innovations improve next-quarter semiconductor margin MAE by 10% vs aggregate export growth.
## Mathematical specification
U_h=V_h/Q_h USD per comparable unit; Δlog V_h=Δlog U_h+Δlog Q_h; aggregate using lagged HS shares w_h; predict firm margin in pp with FX/mix controls. Drop noncomparable quantity units.
## Design
Data: HS final code, value USD, quantity/unit, release revision, KRW, firm segment margins, historical mapping. Availability: First preliminary/revised release separately; HS mapping and segment weights fixed before period; no subsequent final data in early forecast.
Baseline: Lagged margins plus total semiconductor export growth. Candidate: Fixed-basket index decomposition and MIDAS panel. Advanced: Hierarchical product-mix state-space and firm exposure model.
Metrics: margin MAE pp, direction accuracy, product coverage. Go/no-go: ≥10% lower MAE and stable sign under unit/mix sensitivity; halt if quantity coverage insufficient.
Risk: Unit values are not transaction prices; quality changes and memory mix confound.. Capacity: Monthly sector monitor; no daily signal; use licensed prices for trading scenario.
Difficulty: Medium. Production feasibility: High data prototype; medium quantity coverage. Publication potential: Trade price-index measurement and earnings forecasting.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $130k (development, data and maintenance); launch after 5 months; annual operating benefit net of direct incremental execution costs $120k, assumed from 600 analyst hours × $150 plus $30k annual avoided duplicated forecasts. Gross 24-month benefit $190.0k; net ROI +46.2% = (benefit−cost)/cost. At 50% benefit realization ROI -26.9%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $82.1k.
## Sources and novelty
- [Korea Customs Trade Statistics](https://www.tradedata.go.kr/cts/index_eng.do) — HS-code and country trade tables; validate physical unit and classification changes. (page checked 2026-12-07; actual dataset coverage and rights not verified).
- [KITA trade statistics FAQ](https://stat.kita.net/stat/guide/guide_19.screen) — Quantity availability differs by code granularity; use final HS codes and comparable units. (page checked 2026-12-07; actual dataset coverage and rights not verified).
- [Korea Customs November preliminary release, Dec 1 2026](https://www.customs.go.kr/kcs/na/ntt/selectNttInfo.do?bbsId=1362&mi=2891&nttSn=10185204&nttSnUrl=b03a9d261f991a110951aee142529601) — Preliminary November trade release; do not substitute subsequent final figures. (page checked 2026-12-07; actual dataset coverage and rights not verified).
Licensed: Licensed memory contract prices, company estimates and returns. Permissioned: Approved sector exposures for validation (not in public repository).
Batch 14 AI capex supply chain and Batch 20 inventories differ: decomposition of chip export value into comparable unit/quantity signals.
## Status
No data downloaded, implementation, empirical tests or realized economics. See [SPEC](12-korean-chip-unit-value/SPEC.md), [EVALS](12-korean-chip-unit-value/EVALS.md), [SOURCES](12-korean-chip-unit-value/SOURCES.md), [AGENT](12-korean-chip-unit-value/AGENT.md), [SKILL](12-korean-chip-unit-value/SKILL.md), [PROMPT](12-korean-chip-unit-value/PROMPT.md), [TOOLING](12-korean-chip-unit-value/TOOLING.md), [WORKFLOW](12-korean-chip-unit-value/WORKFLOW.md), [RUNTIME](12-korean-chip-unit-value/RUNTIME.md), [PLAN](12-korean-chip-unit-value/PLAN.md), [TASKS](12-korean-chip-unit-value/TASKS.md), [ROADMAP](12-korean-chip-unit-value/ROADMAP.md), [HANDOFF](12-korean-chip-unit-value/HANDOFF.md).

---

## US Intangible Capital Depreciation Identification Bounds
**B13 · Domestic/global quantitative markets · US equities · 95/100 · design only**
## Research question
Intangible-adjusted value rankings depend heavily on unobservable useful lives; point estimates can create false precision. Decision hypothesis: A range of plausible industry-specific depreciation rates yields more stable net-of-cost value rankings and improves holdout ROIC forecast MAE by 5% versus fixed depreciation.
## Mathematical specification
K_i,t(δ)=(1−δ_s)K_i,t−1+R&D_i,t, δ_s∈[δlow_s,δhigh_s]; adjusted book B*=B+K minus already capitalized amount; rank intervals across δ; abstain if sign flips; no double count.
## Design
Data: as-filed R&D, capitalized software/intangibles, book equity, industry, delistings, return/ROIC outcomes. Availability: At EDGAR accession availability; annual/quarterly units align; estimates trained only past data; preserve missing R&D as missing.
Baseline: Standard book-to-market and fixed-depreciation intangible factor. Candidate: Partial-identification rank intervals and abstention. Advanced: Hierarchical depreciation estimation with robust portfolio constraints.
Metrics: ROIC MAE, rank stability, coverage, net turnover-adjusted return. Go/no-go: ≥5% ROIC MAE improvement vs fixed model, rank coverage ≥60%; net return reported not assumed.
Risk: Existing intangible factors are established; proposed novelty is uncertainty bounds, not capitalization itself.. Capacity: Quarterly analysis; limit trade to liquid universe and turnover budget; licensed delisting history required.
Difficulty: Medium. Production feasibility: High prototype; medium empirical. Publication potential: Partial identification of intangible value factor, compare cited papers.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $125k (development, data and maintenance); launch after 5 months; annual operating benefit net of direct incremental execution costs $100k, assumed from 500 analyst hours × $150 plus $25k annual model-validation savings. Gross 24-month benefit $158.3k; net ROI +26.7% = (benefit−cost)/cost. At 50% benefit realization ROI -36.7%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $78.9k.
## Sources and novelty
- [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Submissions and XBRL APIs; use actual accession/publication and original document rather than revised facts. (page checked 2026-12-07; actual dataset coverage and rights not verified).
- [SEC financial statement and notes data](https://www.sec.gov/data-research/sec-markets-data/financial-statement-notes-data-sets) — As-filed numeric and text disclosures in monthly bulk files; availability of individual note fields varies. (page checked 2026-12-07; actual dataset coverage and rights not verified).
- [Eisfeldt, Kim and Papanikolaou, Intangible Value (2020, revised 2021)](https://www.nber.org/papers/w28056) — Existing intangible-adjusted value factor is benchmark, not novelty claim. (page checked 2026-12-07; actual dataset coverage and rights not verified).
- [Eisfeldt et al., Intangible Intensity (2026)](https://www.nber.org/papers/w34882) — Text-based intangible theme scoring; use as literature comparator rather than claiming new text methodology. (page checked 2026-12-07; actual dataset coverage and rights not verified).
Licensed: Licensed survivorship-free fundamentals and total returns. Permissioned: Approved factor risk and execution-cost data (not in public repository).
Batch 18 XBRL cash-conversion lineage targets accrual reversals; here valuation sensitivity to unidentified depreciation.
## Status
No data downloaded, implementation, empirical tests or realized economics. See [SPEC](13-intangible-depreciation-bounds/SPEC.md), [EVALS](13-intangible-depreciation-bounds/EVALS.md), [SOURCES](13-intangible-depreciation-bounds/SOURCES.md), [AGENT](13-intangible-depreciation-bounds/AGENT.md), [SKILL](13-intangible-depreciation-bounds/SKILL.md), [PROMPT](13-intangible-depreciation-bounds/PROMPT.md), [TOOLING](13-intangible-depreciation-bounds/TOOLING.md), [WORKFLOW](13-intangible-depreciation-bounds/WORKFLOW.md), [RUNTIME](13-intangible-depreciation-bounds/RUNTIME.md), [PLAN](13-intangible-depreciation-bounds/PLAN.md), [TASKS](13-intangible-depreciation-bounds/TASKS.md), [ROADMAP](13-intangible-depreciation-bounds/ROADMAP.md), [HANDOFF](13-intangible-depreciation-bounds/HANDOFF.md).

---

## China RMB Fixing Surprise and Offshore Hedge Basis
**B14 · Domestic/global quantitative markets · China / Hong Kong FX · 94/100 · design only**
## Research question
Official fixing and offshore tradable exchange rates may diverge; hedgers need to distinguish a policy signal from ordinary carry. Decision hypothesis: A pre-fix expected-parity residual improves one-day CNH hedge-error MAE by 10% over prior-close basis.
## Mathematical specification
s_t=log(Fix_t)−log(E_{t−}[Fix_t]); b_t=log(CNH_t)−log(CNY_t); min_h E[(r_exposure−h r_hedge)^2]+c|Δh|; h bounded by authorized offshore notional. Quotes USD/CNY convention fixed.
## Design
Data: official central parity, prior CNY close, basket currencies, CNH/CNY quotes, forward points, holidays. Availability: Expectation frozen before fixing; trading decision only after actual publication and executable offshore quote; align local clocks.
Baseline: Prior-close basis and fixed hedge. Candidate: Release-aligned residual + error-correction hedge. Advanced: Regime-switching state-space with robust hedge bounds.
Metrics: hedge RMSE, cost-adjusted tracking error, tail loss. Go/no-go: ≥10% lower hedge RMSE and no worse 95% ES at same cost; no CNY access assumption.
Risk: Fixing formation may change and offshore/onshore access differs; no claim of intervention.. Capacity: Offshore instruments only where approved; depth/spread, rollover and capital constraints.
Difficulty: Medium-high. Production feasibility: Medium-high with licensed prices. Publication potential: Microstructure of segmented FX hedges.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $145k (development, data and maintenance); launch after 7 months; annual operating benefit net of direct incremental execution costs $105k, assumed from $100m eligible hedge exposure × 10.5 bps annual net tracking-cost saving scenario. Gross 24-month benefit $148.8k; net ROI +2.6% = (benefit−cost)/cost. At 50% benefit realization ROI -48.7%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $102.4k.
## Sources and novelty
- [CFETS exchange rate working group](https://www.chinamoney.org.cn/english/cfxerw/) — Daily business-day RMB central parity and historical rates; forward and onshore execution not supplied here. (page checked 2026-12-07; actual dataset coverage and rights not verified).
Licensed: Licensed timestamped CNY/CNH/NDF prices and execution. Permissioned: Approved currency exposure and permitted instruments (not in public repository).
Batch 16 Japan intervention/skew studies official intervention events; this tests daily fixing residual and hedging segmentation.
## Status
No data downloaded, implementation, empirical tests or realized economics. See [SPEC](14-cnh-cny-fixing-surprise/SPEC.md), [EVALS](14-cnh-cny-fixing-surprise/EVALS.md), [SOURCES](14-cnh-cny-fixing-surprise/SOURCES.md), [AGENT](14-cnh-cny-fixing-surprise/AGENT.md), [SKILL](14-cnh-cny-fixing-surprise/SKILL.md), [PROMPT](14-cnh-cny-fixing-surprise/PROMPT.md), [TOOLING](14-cnh-cny-fixing-surprise/TOOLING.md), [WORKFLOW](14-cnh-cny-fixing-surprise/WORKFLOW.md), [RUNTIME](14-cnh-cny-fixing-surprise/RUNTIME.md), [PLAN](14-cnh-cny-fixing-surprise/PLAN.md), [TASKS](14-cnh-cny-fixing-surprise/TASKS.md), [ROADMAP](14-cnh-cny-fixing-surprise/ROADMAP.md), [HANDOFF](14-cnh-cny-fixing-surprise/HANDOFF.md).

---

## US Chapter 11 DIP Priority and Recovery Waterfall
**B15 · Domestic/global quantitative markets · US distressed corporate credit · 93/100 · design only**
## Research question
Headline debt/EBITDA overlooks court-authorized DIP priming and collateral priority; recovery estimates may misrank claims. Decision hypothesis: Court-order-aware priority waterfalls reduce held-out unsecured recovery MAE by 10% versus leverage-only estimates.
## Mathematical specification
R_j=min(C_j,max(A−Σ_{k≺j} R_k,0)) for strictly senior claims j, asset value A and claim cap C_j USD; pari passu group distributes pro rata; scenarios include disputed liens and admin costs; recovery rate R_j/C_j.
## Design
Data: case docket, motion/order date, DIP amount/priority, claims, asset scenario, confirmed plan and distributions. Availability: Only orders/documents publicly available by valuation date; distinguish motion from granted order; labels mature after actual distribution.
Baseline: Leverage and industry median recovery. Candidate: Evidence-extracted legal-priority waterfall and scenario bounds. Advanced: Bayesian asset value with disputed-claim scenarios and censored recovery.
Metrics: recovery MAE pp, interval coverage, extraction precision. Go/no-go: ≥10% lower MAE, ≥98% priority extraction precision on adjudicated sample; no inferred missing order.
Risk: RECAP coverage selection; recoveries delayed; legal interpretation requires specialist.. Capacity: Research sample 100 cases target; paid docket data and licensed bond histories gate scaling.
Difficulty: High. Production feasibility: Medium; case completeness blocker. Publication potential: Document-grounded recovery bounds.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $165k (development, data and maintenance); launch after 9 months; annual operating benefit net of direct incremental execution costs $100k, assumed from 400 analyst hours × $150 plus $40k annual avoided manual case work. Gross 24-month benefit $125.0k; net ROI -24.2% = (benefit−cost)/cost. At 50% benefit realization ROI -62.1%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $132.0k.
## Sources and novelty
- [US Courts bankruptcy filings statistics](https://www.uscourts.gov/data-news/reports/statistical-reports/bankruptcy-filings-statistics) — Aggregate bankruptcy filings, not individual creditor recoveries. (page checked 2026-12-07; actual dataset coverage and rights not verified).
- [Free Law Project RECAP API documentation](https://wiki.free.law/c/courtlistener/help/api/rest/v4/recap) — Docket retrieval and document access documentation; completeness and paid access vary. (page checked 2026-12-07; actual dataset coverage and rights not verified).
- [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Submissions and XBRL APIs; use actual accession/publication and original document rather than revised facts. (page checked 2026-12-07; actual dataset coverage and rights not verified).
Licensed: Licensed restructuring case and bond recovery databases/PACER access. Permissioned: Approved analyst annotations and portfolios (not in public repository).
Prior BDC marks and frontier DSA address different credit assets; no previous court-ordered priority waterfall.
## Status
No data downloaded, implementation, empirical tests or realized economics. See [SPEC](15-dip-recovery-waterfall/SPEC.md), [EVALS](15-dip-recovery-waterfall/EVALS.md), [SOURCES](15-dip-recovery-waterfall/SOURCES.md), [AGENT](15-dip-recovery-waterfall/AGENT.md), [SKILL](15-dip-recovery-waterfall/SKILL.md), [PROMPT](15-dip-recovery-waterfall/PROMPT.md), [TOOLING](15-dip-recovery-waterfall/TOOLING.md), [WORKFLOW](15-dip-recovery-waterfall/WORKFLOW.md), [RUNTIME](15-dip-recovery-waterfall/RUNTIME.md), [PLAN](15-dip-recovery-waterfall/PLAN.md), [TASKS](15-dip-recovery-waterfall/TASKS.md), [ROADMAP](15-dip-recovery-waterfall/ROADMAP.md), [HANDOFF](15-dip-recovery-waterfall/HANDOFF.md).

---

## India Small-Cap Mutual Fund Flow Pressure and Exit Costs
**B16 · Domestic/global quantitative markets · India domestic equities · 92/100 · design only**
## Research question
Fund category subscriptions and redemptions may be large relative to small-cap trading depth; ownership snapshots alone miss flow pressure. Decision hypothesis: Flow-to-lagged-holdings pressure improves next-month liquidity-tail pinball loss by 10% vs ADV and volatility.
## Mathematical specification
P_i,t=Σ_f Flow_f,t w_i,f,t−1 / max(ADV_i,t−1,ε), in trading days; Flow INR, w lagged portfolio share, ADV INR/day. Estimate Q90(spread/impact|P,X); cap proposed trade ≤5% trailing ADV and actual mandate.
## Design
Data: AMFI release category flows, fund-level flows/AUM, lagged disclosed holdings, ADV, quotes, fees. Availability: Only published monthly reports and previously available holdings; fund-level missingness not imputed from aggregate as fact.
Baseline: ADV/volatility-only liquidity risk. Candidate: Flow-weighted pressure quantile panel. Advanced: Hierarchical fund redemption scenarios and nonlinear impact.
Metrics: pinball loss, tail alert recall, realized slippage. Go/no-go: ≥10% lower pinball loss with matched alert rate; stable across excluded fund families.
Risk: Flows react to returns; public aggregate insufficient for stock attribution.. Capacity: Start category-level monitor; fund-level data and capacity constraints required for execution.
Difficulty: Medium-high. Production feasibility: High aggregate monitor; medium stock-level. Publication potential: Flow-to-market-depth transmission.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $140k (development, data and maintenance); launch after 7 months; annual operating benefit net of direct incremental execution costs $110k, assumed from $100m turnover × 11 bps annual avoided execution cost. Gross 24-month benefit $155.8k; net ROI +11.3% = (benefit−cost)/cost. At 50% benefit realization ROI -44.3%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $98.8k.
## Sources and novelty
- [AMFI monthly data](https://www.amfiindia.com/research-information/amfi-monthly) — Published monthly fund reports; category aggregates alone cannot identify stock-level flows. (page checked 2026-12-07; actual dataset coverage and rights not verified).
Licensed: Licensed fund-level flows, holdings, executable Indian equity data. Permissioned: Approved orders and slippage for validation (not in public repository).
Batch 20 13F ownership crowding measures reported ownership stocks; here fund subscriptions/redemptions and exit impact in India.
## Status
No data downloaded, implementation, empirical tests or realized economics. See [SPEC](16-india-smallcap-flow-impact/SPEC.md), [EVALS](16-india-smallcap-flow-impact/EVALS.md), [SOURCES](16-india-smallcap-flow-impact/SOURCES.md), [AGENT](16-india-smallcap-flow-impact/AGENT.md), [SKILL](16-india-smallcap-flow-impact/SKILL.md), [PROMPT](16-india-smallcap-flow-impact/PROMPT.md), [TOOLING](16-india-smallcap-flow-impact/TOOLING.md), [WORKFLOW](16-india-smallcap-flow-impact/WORKFLOW.md), [RUNTIME](16-india-smallcap-flow-impact/RUNTIME.md), [PLAN](16-india-smallcap-flow-impact/PLAN.md), [TASKS](16-india-smallcap-flow-impact/TASKS.md), [ROADMAP](16-india-smallcap-flow-impact/ROADMAP.md), [HANDOFF](16-india-smallcap-flow-impact/HANDOFF.md).

---

## UK Gilt LDI Nonlinear Duration-Liquidity Feedback
**B17 · Domestic/global quantitative markets · United Kingdom rates · 91/100 · design only**
## Research question
A linear DV01 stress ignores nonlinear forced selling when derivative margin drains pension liquidity. Decision hypothesis: Liquidity-triggered convex feedback improves held-out gilt curve stress-tail calibration over duration-only stress.
## Mathematical specification
Sell_s=max(0,VM_s−B_s)/cash_per_unit; Δy_s=shock_s+λ Sell_s; VM_s from signed derivative value change GBP, B liquid cash GBP, λ yield bps/unit sold; cap sales by eligible holdings, require stable or bounded fixed point.
## Design
Data: nominal/real gilt curves, swap DV01 proxies, stress buffer scenarios, market depth and historical liquidity. Availability: BoE curves only after published following-day update; no use of same-day future public curve; stress scenarios use as-of exposures.
Baseline: Linear duration shock with fixed liquidity cost. Candidate: Piecewise threshold feedback simulation. Advanced: Heterogeneous agent fixed point with endogenous market depth.
Metrics: tail exceedance calibration, stress yield error, sensitivity. Go/no-go: ≥10% lower holdout stress quantile loss; no calibration exclusively on 2022; bounded results under shocks.
Risk: Public curves do not reveal actual LDI leverage; microdata access required to validate causality.. Capacity: Scenario/risk tool only initially; no implied tradable gilt levels.
Difficulty: High. Production feasibility: Medium; leverage calibration blocker. Publication potential: Nonlinear systemic rates stress.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $160k (development, data and maintenance); launch after 8 months; annual operating benefit net of direct incremental execution costs $80k, assumed from 400 stress-review hours × $150 plus $20k annual scenario tooling savings. Gross 24-month benefit $106.7k; net ROI -33.3% = (benefit−cost)/cost. At 50% benefit realization ROI -66.7%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $120.0k.
## Sources and novelty
- [BoE UK yield curves](https://www.bankofengland.co.uk/statistics/yield-curves) — Fitted curves targeted for publication by noon following business day; not live executable quotes. (page checked 2026-12-07; actual dataset coverage and rights not verified).
- [Pinter, An anatomy of the 2022 gilt market crisis (2023)](https://www.bankofengland.co.uk/working-paper/2023/an-anatomy-of-the-2022-gilt-market-crisis) — Transaction-level research documents LDI selling and illiquidity in 2022; underlying microdata not public. (page checked 2026-12-07; actual dataset coverage and rights not verified).
Licensed: Licensed gilt/swap tick data and liquidity measures. Permissioned: Approved representative LDI exposure/liquidity scenarios (not in public repository).
Batch 15 covariance controller and Batch 18 pension rebalancing target allocation; this models sterling duration feedback and liquidity risk.
## Status
No data downloaded, implementation, empirical tests or realized economics. See [SPEC](17-gilt-ldi-convexity-stress/SPEC.md), [EVALS](17-gilt-ldi-convexity-stress/EVALS.md), [SOURCES](17-gilt-ldi-convexity-stress/SOURCES.md), [AGENT](17-gilt-ldi-convexity-stress/AGENT.md), [SKILL](17-gilt-ldi-convexity-stress/SKILL.md), [PROMPT](17-gilt-ldi-convexity-stress/PROMPT.md), [TOOLING](17-gilt-ldi-convexity-stress/TOOLING.md), [WORKFLOW](17-gilt-ldi-convexity-stress/WORKFLOW.md), [RUNTIME](17-gilt-ldi-convexity-stress/RUNTIME.md), [PLAN](17-gilt-ldi-convexity-stress/PLAN.md), [TASKS](17-gilt-ldi-convexity-stress/TASKS.md), [ROADMAP](17-gilt-ldi-convexity-stress/ROADMAP.md), [HANDOFF](17-gilt-ldi-convexity-stress/HANDOFF.md).

---

## South African PGM Powertrain-Mix Demand and Relative Margin
**B18 · Domestic/global quantitative markets · South Africa / global autos / platinum and palladium · 90/100 · design only**
## Research question
EV and hybrid adoption affect autocatalyst demand differently; headline total vehicle sales can obscure PGM-specific demand. Decision hypothesis: Powertrain-weighted PGM demand scenarios improve annual producer margin forecasts by 10% vs aggregate auto sales and metal prices.
## Mathematical specification
D_m,t=Σ_p N_p,t ℓ_m,p,t; N vehicles by powertrain, ℓ grams of metal m per vehicle, D grams; margin=Σ_m P_m Q_m−cost; loading intervals, no assumed exact substitution, regional mix constraints.
## Design
Data: IEA sales by powertrain, USGS supply, loadings ranges, producer volumes/cost, prices and FX. Availability: Use only observed historical EV data released at t; projections explicit scenario, never actual; annual report release vintages.
Baseline: Aggregate car sales and trailing PGM prices. Candidate: Physical demand accounting with scenario ranges. Advanced: Hierarchical substitution elasticity and producer margin model.
Metrics: margin MAE, demand interval coverage, sensitivity. Go/no-go: ≥10% lower margin MAE; rank stability across loading bounds; if not, publish scenario only.
Risk: Unknown catalyst loadings and recycled supply; metal prices endogenous.. Capacity: Quarterly/annual scenario tool; commodity hedges require licensed price/depth and contract basis.
Difficulty: Medium. Production feasibility: High scenario; medium empirical. Publication potential: Physical input substitution and uncertainty bounds.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $140k (development, data and maintenance); launch after 7 months; annual operating benefit net of direct incremental execution costs $75k, assumed from 375 analyst hours × $160 plus $15k annual reusable data savings. Gross 24-month benefit $106.3k; net ROI -24.1% = (benefit−cost)/cost. At 50% benefit realization ROI -62.1%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $98.8k.
## Sources and novelty
- [USGS platinum-group metals statistics](https://www.usgs.gov/centers/national-minerals-information-center/platinum-group-metals-statistics-and-information) — Commodity industry statistics; not real-time prices or vehicle catalyst loadings. (page checked 2026-12-07; actual dataset coverage and rights not verified).
- [IEA Global EV Data Explorer](https://www.iea.org/data-and-statistics/data-tools/global-ev-data-explorer) — Historical and projected EV data; separate projections from observations. (page checked 2026-12-07; actual dataset coverage and rights not verified).
Licensed: Licensed PGM prices, catalyst loadings, producer estimates. Permissioned: Approved commodity/producer exposure scenarios (not in public repository).
Earlier fertilizer and palm-oil substitution involve agriculture; this is automotive technology mix and PGM margins.
## Status
No data downloaded, implementation, empirical tests or realized economics. See [SPEC](18-pgm-powertrain-substitution/SPEC.md), [EVALS](18-pgm-powertrain-substitution/EVALS.md), [SOURCES](18-pgm-powertrain-substitution/SOURCES.md), [AGENT](18-pgm-powertrain-substitution/AGENT.md), [SKILL](18-pgm-powertrain-substitution/SKILL.md), [PROMPT](18-pgm-powertrain-substitution/PROMPT.md), [TOOLING](18-pgm-powertrain-substitution/TOOLING.md), [WORKFLOW](18-pgm-powertrain-substitution/WORKFLOW.md), [RUNTIME](18-pgm-powertrain-substitution/RUNTIME.md), [PLAN](18-pgm-powertrain-substitution/PLAN.md), [TASKS](18-pgm-powertrain-substitution/TASKS.md), [ROADMAP](18-pgm-powertrain-substitution/ROADMAP.md), [HANDOFF](18-pgm-powertrain-substitution/HANDOFF.md).

---

## International ETF Holiday Fair-Value Hedge Error
**B19 · Domestic/global quantitative markets · US-listed funds holding Asia/Europe equities · 89/100 · design only**
## Research question
Underlying exchanges may be closed while ETFs trade, so reported premium can mix stale valuation with genuine liquidity cost. Decision hypothesis: Market-clock-adjusted proxy fair value reduces next-open basket hedge error by 10% versus unadjusted local-close NAV and simple regional beta.
## Mathematical specification
FV_t=Σ_i w_i P_i,last FX_i,t exp(β_i r_proxy,t); weights known at t, P local close and FX USD conversion; hedge z minimizes expected squared reopening error plus costs; cap participation and no claim of creation access.
## Design
Data: ETF quotes, public holdings snapshots, official NAV methodology, local calendars/closes, FX and proxy futures. Availability: Freeze as-of holdings and local market close; only proxy moves observed before decision; next open is outcome, not feature.
Baseline: Local-close NAV and simple regional beta. Candidate: Market-clock conditional fair-value interval. Advanced: Kalman latent value with asynchronous observations and robust hedge.
Metrics: next-open hedge RMSE, interval coverage, net spread cost. Go/no-go: ≥10% lower RMSE vs both baselines; report official fair-valued NAV separately; no arbitrage claim.
Risk: ETF portfolio may change and fair valuation vendor methodology is unknown.. Capacity: Shadow only for liquid ETFs; include FX and hedge bid/ask, no AP assumption.
Difficulty: Medium. Production feasibility: Medium-high; timestamped pricing gate. Publication potential: Asynchronous portfolio valuation.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $135k (development, data and maintenance); launch after 6 months; annual operating benefit net of direct incremental execution costs $100k, assumed from $100m annual eligible hedge turnover × 10 bps avoided tracking cost. Gross 24-month benefit $150.0k; net ROI +11.1% = (benefit−cost)/cost. At 50% benefit realization ROI -44.4%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $90.0k.
## Sources and novelty
- [SEC filing example on international fair valuation](https://www.sec.gov/Archives/edgar/data/1415726/000143774923011700/inetfs20230419c_497.htm) — Example of different international closing times and valuation adjustments; not universal NAV methodology. (page checked 2026-12-07; actual dataset coverage and rights not verified).
- [SEC N-PORT datasets](https://www.sec.gov/data-research/sec-markets-data/form-n-port-data-sets) — Publicly disseminated fund holdings; bulk releases quarterly, cannot establish individual loan-return clocks or owner-specific permissions. (page checked 2026-12-07; actual dataset coverage and rights not verified).
Licensed: Licensed synchronized ETF and constituent prices, historical holdings. Permissioned: Approved basket hedge and execution data (not in public repository).
Batch 14 TRACE credit ETF stress is bond illiquidity; Batch 16 ADR price discovery is cross-listed single stocks; this is holiday basket fair value.
## Status
No data downloaded, implementation, empirical tests or realized economics. See [SPEC](19-international-etf-holiday-nav/SPEC.md), [EVALS](19-international-etf-holiday-nav/EVALS.md), [SOURCES](19-international-etf-holiday-nav/SOURCES.md), [AGENT](19-international-etf-holiday-nav/AGENT.md), [SKILL](19-international-etf-holiday-nav/SKILL.md), [PROMPT](19-international-etf-holiday-nav/PROMPT.md), [TOOLING](19-international-etf-holiday-nav/TOOLING.md), [WORKFLOW](19-international-etf-holiday-nav/WORKFLOW.md), [RUNTIME](19-international-etf-holiday-nav/RUNTIME.md), [PLAN](19-international-etf-holiday-nav/PLAN.md), [TASKS](19-international-etf-holiday-nav/TASKS.md), [ROADMAP](19-international-etf-holiday-nav/ROADMAP.md), [HANDOFF](19-international-etf-holiday-nav/HANDOFF.md).

---

## US Corporate Defined-Benefit Pension Discount-Rate Exposure
**B20 · Domestic/global quantitative markets · US listed corporates / credit and equity · 88/100 · design only**
## Research question
Corporate pension funded-status changes can affect contributions, leverage and future cash flows independently of operating earnings. Decision hypothesis: Disclosure-derived liability duration and asset allocation improve next-year contribution-risk MAE by 10% over funded status alone.
## Mathematical specification
ΔL≈−D_L L Δy+0.5 C_L L Δy²; ΔA=Σ_k A_k r_k; deficit=max(L+ΔL−A−ΔA,0); L,A USD, D years, C year²; constrain scenarios to disclosed plan and distinguish economic from accounting contributions.
## Design
Data: as-filed pension note assets/liabilities, discount rate, sensitivities, planned contributions, asset mix, yield/returns. Availability: At filing accession; do not use later amended note; current yield scenario not realized future cash flow; holdout next annual contribution.
Baseline: Funded ratio and trailing contributions. Candidate: Disclosure-based duration/asset stress and panel forecast. Advanced: Hierarchical plan-level duration inference and stochastic cash-flow policy.
Metrics: contribution MAE USD scaled by assets, stress ranking, extraction accuracy. Go/no-go: ≥10% lower MAE and ≥98% verified numeric field precision; separate contributions from accounting expense.
Risk: Discount-rate sensitivity disclosure incomplete; funding regulation and sponsor discretion confound.. Capacity: Annual risk research first; public accounting not position-level hedge; no trading assumed.
Difficulty: Medium. Production feasibility: High prototype; medium empirical. Publication potential: Pension disclosure sensitivity and cash-flow risk.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $115k (development, data and maintenance); launch after 5 months; annual operating benefit net of direct incremental execution costs $95k, assumed from 500 analyst hours × $150 plus $20k annual avoided model rework. Gross 24-month benefit $150.4k; net ROI +30.8% = (benefit−cost)/cost. At 50% benefit realization ROI -34.6%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $72.6k.
## Sources and novelty
- [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Submissions and XBRL APIs; use actual accession/publication and original document rather than revised facts. (page checked 2026-12-07; actual dataset coverage and rights not verified).
- [SEC financial statement and notes data](https://www.sec.gov/data-research/sec-markets-data/financial-statement-notes-data-sets) — As-filed numeric and text disclosures in monthly bulk files; availability of individual note fields varies. (page checked 2026-12-07; actual dataset coverage and rights not verified).
Licensed: Licensed issuer bond spreads, equity returns and pension data. Permissioned: Approved credit scenarios/holdings (not in public repository).
Batch 18 global pension rebalancing concerns pension portfolio trades; this addresses corporate sponsor liabilities and contributions.
## Status
No data downloaded, implementation, empirical tests or realized economics. See [SPEC](20-corporate-pension-rate-sensitivity/SPEC.md), [EVALS](20-corporate-pension-rate-sensitivity/EVALS.md), [SOURCES](20-corporate-pension-rate-sensitivity/SOURCES.md), [AGENT](20-corporate-pension-rate-sensitivity/AGENT.md), [SKILL](20-corporate-pension-rate-sensitivity/SKILL.md), [PROMPT](20-corporate-pension-rate-sensitivity/PROMPT.md), [TOOLING](20-corporate-pension-rate-sensitivity/TOOLING.md), [WORKFLOW](20-corporate-pension-rate-sensitivity/WORKFLOW.md), [RUNTIME](20-corporate-pension-rate-sensitivity/RUNTIME.md), [PLAN](20-corporate-pension-rate-sensitivity/PLAN.md), [TASKS](20-corporate-pension-rate-sensitivity/TASKS.md), [ROADMAP](20-corporate-pension-rate-sensitivity/ROADMAP.md), [HANDOFF](20-corporate-pension-rate-sensitivity/HANDOFF.md).
