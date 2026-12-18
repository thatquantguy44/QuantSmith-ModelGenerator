# Full research report — Batch 24
Status: proposed, no measured empirical results. Research prioritization scores editorial.

# Spin-Off Loan Multi-Asset Entitlement Ledger
**A — Securities finance | US equities | 97/100 | proposal only**

Decision/problem: Resolve parent, child and fractional cash obligations without treating unsettled claims as inventory.

H1 / preregistered proposed gate: Catch every seeded omission/duplicate and cut verified exception costs 20%.

Mathematical design: e_j=q a_j−d_j; q eligible loan shares, a_j approved entitlement per share in asset j, d_j settled delivery. Unpaid quantities nonnegative except approved reversals; cash-in-lieu separate.

Data and availability: loan_id,event_id,asset,record date,ratio,settlement IDs; use accepted announcement versions known by decision, never final fractional price before release. All rows require observed_at, published_at, available_at, version, source and license; available_at≤decision_at.

Baseline: parent-only quantity reconciliation. Candidate: rational arithmetic multi-asset ledger. Advanced: SMT-verified obligation DAG.

Evaluation: unexplained quantity per asset and cost; revised ratio, fraction, duplicate settlement fixtures. Risk: custodian distribution need not equal contractual borrower obligation.

Economics: Illustrative only, not measured: 24-month project expenditure $110k (engineering, data, maintenance); annual operating benefit $125k net of incremental execution costs, assumed after 4 months. Driver: 1,000 avoided exceptions × $125 net annually. ROI=(B*(24-d)/12−C)/C=+89.4%; 50% benefit=-5.3%; zero benefit=−100%; break-even annual benefit $66.0k. No double counting; actual capacity/adoption/costs unverified.

Difficulty/feasibility/publication: Medium; formal conservation across assets. Difficulty medium (editorial assumption). Novelty relative to archive: Prior stock split adjusts one quantity; this creates multiple child obligations.

Public source starting points checked December 18, 2026:
- [DTCC distributions](https://www.dtcc.com/products-and-services/asset-services/corporate-actions-processing/distributions) — Spin-offs and other distributions; not open participant records.
- [SEC EDGAR API](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Submission histories and XBRL; footnotes require evidence parsing.

Licensed: corporate-action and identifier history. Permissioned: approved agreement and delivery records; never publish records. No exact entitlement or paper-level novelty established. Tool proposals: Decimal, fractions, Polars, Hypothesis, Z3.

---

# Repo Ex-Coupon Collateral Coverage Discontinuity
**A — Securities finance | US/UK bonds | 96/100 | proposal only**

Decision/problem: Separate coupon detachment valuation changes from genuine margin deficits.

H1 / preregistered proposed gate: Reduce false margin alerts 25% with zero seeded missed coverage deficits.

Mathematical design: G=R−[Σ_i q_i(P_i+AI_i)(1−h_i)/100+E]; R required coverage, q face, P clean price, AI accrued per 100, h haircut, E explicitly eligible receivable; otherwise E=0.

Data and availability: bond, coupon schedule, price convention, ex-date, receivable status, haircut; as-of approved terms and marks before margin run. All rows require observed_at, published_at, available_at, version, source and license; available_at≤decision_at.

Baseline: clean price or stale dirty mark. Candidate: coupon-state coverage ledger. Advanced: scenario bounds for delayed coupon receipts.

Evaluation: false alerts, missed deficits and cent reconciliation; negative AI where allowed and double count fixtures. Risk: coupon receipt/ownership and ex-date conventions differ.

Economics: Illustrative only, not measured: 24-month project expenditure $120k (engineering, data, maintenance); annual operating benefit $110k net of incremental execution costs, assumed after 5 months. Driver: 1,100 investigations × $100 net annually. ROI=(B*(24-d)/12−C)/C=+45.1%; 50% benefit=-27.4%; zero benefit=−100%; break-even annual benefit $75.8k. No double counting; actual capacity/adoption/costs unverified.

Difficulty/feasibility/publication: High conditional on terms; valuation error taxonomy. Difficulty medium (editorial assumption). Novelty relative to archive: Not repo coupon cash-flow netting or principal accrual; target eligible coverage.

Public source starting points checked December 18, 2026:
- [ICMA repo introduction](https://www.isma.org/market-practice-and-regulatory-policy/repo-and-collateral-markets/icma-ercc-publications/frequently-asked-questions-on-repo/1-what-is-a-repo/) — Temporary collateral use; not specific legal terms.
- [Treasury MSPD](https://fiscaldata.treasury.gov/datasets/monthly-statement-public-debt/) — CUSIP maturity and coupon schedule; November vintage updated December 4.

Licensed: clean/dirty marks and local bond calendars. Permissioned: authorized margin agreements and settled coupon records; never publish records. No exact entitlement or paper-level novelty established. Tool proposals: QuantLib, Decimal, Polars, Hypothesis.

---

# Floating Repo Reset Exposure Hedge
**A — Securities finance | US dollar repo | 95/100 | proposal only**

Decision/problem: Size hedges to reset-sensitive cash flows rather than choose financing tenor.

H1 / preregistered proposed gate: Reduce 20-day financing cash-flow RMSE 10% at same liquidity budget.

Mathematical design: min_x Σ_s p_s(Σ_i N_i Δ_i Δr_{b(i),s}−Σ_k x_k H_ks)^2+λΣ_k c_k|x_k|; N financed dollars, Δ year fraction, Δr reset shock, H hedge payoff dollars; margin/DV01 limits.

Data and availability: reset date, index, lag, notional, day count, futures/OIS bid/ask; only pre-decision quotes and first available fixings. All rows require observed_at, published_at, available_at, version, source and license; available_at≤decision_at.

Baseline: static notional hedge. Candidate: constrained least squares reset buckets. Advanced: distributionally robust hedge with basis and margin scenarios.

Evaluation: cash-flow RMSE, ES95, margin; sign reversal and basis shocks. Risk: benchmark not equivalent to book funding; hedge may worsen tail.

Economics: Illustrative only, not measured: 24-month project expenditure $150k (engineering, data, maintenance); annual operating benefit $110k net of incremental execution costs, assumed after 6 months. Driver: $1bn eligible average funding × 1.1bp net annual risk-cost assumption. ROI=(B*(24-d)/12−C)/C=+10.0%; 50% benefit=-45.0%; zero benefit=−100%; break-even annual benefit $100.0k. No double counting; actual capacity/adoption/costs unverified.

Difficulty/feasibility/publication: Medium; basis-sensitive cash-flow hedging. Difficulty medium-high (editorial assumption). Novelty relative to archive: Prior term structure selects tenor; reset convention audits accrual, not risk hedge.

Public source starting points checked December 18, 2026:
- [NY Fed rate methodology](https://www.newyorkfed.org/markets/reference-rates/additional-information-about-reference-rates) — Rate methodology; not individual funding exposures.
- [OFR repo data](https://www.financialresearch.gov/short-term-funding-monitor/datasets/repo/) — Aggregate data, preliminary 15:00 ET; cleared one-business-day and tri-party two-business-day lag generally.

Licensed: executable OIS/futures historical quotes. Permissioned: approved contracts and hedge budgets; never publish records. No exact entitlement or paper-level novelty established. Tool proposals: numpy, cvxpy, scipy, QuantLib.

---

# SOMA Small-Value Exercise Demand Decontamination
**A — Securities finance | US Treasury lending | 94/100 | proposal only**

Decision/problem: Separate test exercises from ordinary auction scarcity features.

H1 / preregistered proposed gate: Cut false scarcity alerts on exercises 20% and improve next-session pinball loss 5%.

Mathematical design: s_it=Q_bid,ordinary/max(Q_available,ε); tag ordinary only if known by t, never infer from low volume. Forecast conditional qτ(s_i,t+1).

Data and availability: operation_id,CUSIP,submission,acceptance,availability,type,announcement and result time; version amended dates; abstain on unknown type. All rows require observed_at, published_at, available_at, version, source and license; available_at≤decision_at.

Baseline: pool operations by date. Candidate: tagged quantile forecast. Advanced: hierarchical censored-demand model.

Evaluation: alert false-positive, pinball loss, tag precision 98%; same-day dual auctions and reschedule. Risk: voluntary participants not whole market; public availability may be incomplete.

Economics: Illustrative only, not measured: 24-month project expenditure $95k (engineering, data, maintenance); annual operating benefit $75k net of incremental execution costs, assumed after 4 months. Driver: 750 avoided alert reviews × $100 annually. ROI=(B*(24-d)/12−C)/C=+31.6%; 50% benefit=-34.2%; zero benefit=−100%; break-even annual benefit $57.0k. No double counting; actual capacity/adoption/costs unverified.

Difficulty/feasibility/publication: High; public measurement-bias research. Difficulty medium (editorial assumption). Novelty relative to archive: Prior specials relative value and benchmark outage do not separate operational exercises.

Public source starting points checked December 18, 2026:
- [NY Fed exercise policy](https://www.newyorkfed.org/markets/opolicy/operating_policy_261124) — November 24 announcement updated to reschedule exercise to December 17.
- [NY Fed dashboard](https://www.newyorkfed.org/markets/data-hub?form=MG0AV3) — December 17 ordinary auction $34,637m submitted/$34,566m accepted; separate exercise $63m submitted/accepted. Preserve archived releases.

Licensed: CUSIP repo/borrow depth. Permissioned: approved alert dispositions if available; never publish records. No exact entitlement or paper-level novelty established. Tool proposals: Polars, DuckDB, statsmodels, scikit-learn.

---

# Voluntary Tender Election Fulfillment on Open Loans
**A — Securities finance | US/EU equity lending | 93/100 | proposal only**

Decision/problem: Fulfill owner-authorized elections before cutoff without overriding rights.

H1 / preregistered proposed gate: Reduce weighted unmet eligible elections 10%, zero unauthorized instructions.

Mathematical design: min Σ_o p_o u_o+Σ_or c_r x_or; Σ_r x_or+u_o=D_o; D election shares, x feasible settled shares, u unmet, p opportunity loss; route capacity and owner rights hard.

Data and availability: election,loan,owner authorization,option,cutoff,return ack,settlement; proration only when released; decisions before approved deadline. All rows require observed_at, published_at, available_at, version, source and license; available_at≤decision_at.

Baseline: first-come recall. Candidate: deadline min-cost flow. Advanced: stochastic completion and tender proration.

Evaluation: weighted unmet, expense, deadlines; revoked election and revised cutoff. Risk: tender eligibility and acceptance distinct; no overrides.

Economics: Illustrative only, not measured: 24-month project expenditure $130k (engineering, data, maintenance); annual operating benefit $100k net of incremental execution costs, assumed after 6 months. Driver: 500 elections × $200 net avoidable cost annually. ROI=(B*(24-d)/12−C)/C=+15.4%; 50% benefit=-42.3%; zero benefit=−100%; break-even annual benefit $86.7k. No double counting; actual capacity/adoption/costs unverified.

Difficulty/feasibility/publication: Medium; constrained corporate-action operations. Difficulty medium-high (editorial assumption). Novelty relative to archive: Proxy recall concerns voting; spin-offs are mandatory entitlements.

Public source starting points checked December 18, 2026:
- [DTCC reorganizations](https://www.dtcc.com/products-and-services/asset-services/corporate-actions-processing/reorganizations) — Election workflow reference, not open historical election records.
- [SEC EDGAR API](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Submission histories and XBRL; footnotes require evidence parsing.

Licensed: historical offer terms and corporate actions. Permissioned: authorized elections and loan events; never publish records. No exact entitlement or paper-level novelty established. Tool proposals: OR-Tools, SimPy, Polars, lifelines.

---

# Margin Minimum Transfer Amount Residual Risk
**A — Securities finance | US/EU bilateral SFT | 92/100 | proposal only**

Decision/problem: Manage approved call timing under thresholds and rounding.

H1 / preregistered proposed gate: Reduce margin processing expense 10% without increased tail uncovered exposure.

Mathematical design: m_t=Round_l(G_t)1{|Round_l(G_t)|≥M}; G contractual signed gap, l rounding increment, M minimum transfer; ES95(max(G−settled_m,0))≤ approved risk budget. Mandatory calls forced.

Data and availability: agreement,threshold,MTA,rounding,marks,call and settlement timestamps; approved version only, pending call not settled. All rows require observed_at, published_at, available_at, version, source and license; available_at≤decision_at.

Baseline: call whenever eligible threshold reached. Candidate: discrete-event residual ledger. Advanced: constrained MDP with settlement lag.

Evaluation: cost, uncovered ES, reconciliation; threshold equality, negative return, rounding to zero. Risk: contract rules differ; no discretionary delay of required calls.

Economics: Illustrative only, not measured: 24-month project expenditure $120k (engineering, data, maintenance); annual operating benefit $95k net of incremental execution costs, assumed after 5 months. Driver: 950 net avoided discretionary manual actions × $100 annually. ROI=(B*(24-d)/12−C)/C=+25.3%; 50% benefit=-37.3%; zero benefit=−100%; break-even annual benefit $75.8k. No double counting; actual capacity/adoption/costs unverified.

Difficulty/feasibility/publication: High synthetic; friction/protection study. Difficulty medium (editorial assumption). Novelty relative to archive: Not haircut hysteresis or quotation semantics: exposure residual discretization.

Public source starting points checked December 18, 2026:
- [ICMA repo introduction](https://www.isma.org/market-practice-and-regulatory-policy/repo-and-collateral-markets/icma-ercc-publications/frequently-asked-questions-on-repo/1-what-is-a-repo/) — Temporary collateral use; not specific legal terms.
- [OFR repo data](https://www.financialresearch.gov/short-term-funding-monitor/datasets/repo/) — Aggregate data, preliminary 15:00 ET; cleared one-business-day and tri-party two-business-day lag generally.

Licensed: marks and margin services. Permissioned: approved agreement/call events; never publish records. No exact entitlement or paper-level novelty established. Tool proposals: Decimal, SimPy, numpy, Hypothesis.

---

# Securities Loan Indemnity Deductible Attachment
**A — Securities finance | US agency lending | 91/100 | proposal only**

Decision/problem: Estimate contract-specific contingent indemnity layers.

H1 / preregistered proposed gate: Improve stress-cost MAE 10% over proportional allocation and reproduce fixture payouts exactly.

Mathematical design: P_s=min(L,max(0,X_s−D)); X covered loss, D deductible, L limit; expected payout Σp_s P_s plus capital/expense. Exclusions applied first.

Data and availability: coverage ID, exclusions, limits, loss definition, collateral closeout; known approved scope before quote; realized loss labels later. All rows require observed_at, published_at, available_at, version, source and license; available_at≤decision_at.

Baseline: proportional notional cost. Candidate: payout waterfall Monte Carlo. Advanced: robust tail allocation with sparse-loss bounds.

Evaluation: payout exactness, stress MAE; exclusions and exhausted aggregate limit. Risk: deductibles are hypothetical contract terms, not universal market features.

Economics: Illustrative only, not measured: 24-month project expenditure $155k (engineering, data, maintenance); annual operating benefit $90k net of incremental execution costs, assumed after 7 months. Driver: $300m hypothetical covered balance × 3bp avoided annual underpricing. ROI=(B*(24-d)/12−C)/C=-17.7%; 50% benefit=-58.9%; zero benefit=−100%; break-even annual benefit $109.4k. No double counting; actual capacity/adoption/costs unverified.

Difficulty/feasibility/publication: Low-medium; contingent guarantee layer pricing. Difficulty high (editorial assumption). Novelty relative to archive: Wrong-way risk models loss; sponsor guaranty is different protection.

Public source starting points checked December 18, 2026:
- [SEC EDGAR API](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Submission histories and XBRL; footnotes require evidence parsing.
- [ICMA repo introduction](https://www.isma.org/market-practice-and-regulatory-policy/repo-and-collateral-markets/icma-ercc-publications/frequently-asked-questions-on-repo/1-what-is-a-repo/) — Temporary collateral use; not specific legal terms.

Licensed: credit and liquidation marks. Permissioned: authorized coverage terms and claims; never publish records. No exact entitlement or paper-level novelty established. Tool proposals: numpy, scipy, Decimal, Hypothesis.

---

# Pre-Match Settlement Exception Intervention Value
**A — Securities finance | US/EU settlements | 90/100 | proposal only**

Decision/problem: Prioritize unmatched instruction reviews by incremental preventable loss.

H1 / preregistered proposed gate: Improve timely resolutions per analyst hour 10% without missing mandatory cases.

Mathematical design: max Σ_i x_i(τ_i L_i−c_i), Σ_i x_i t_i≤T; τ incremental resolution probability, L avoidable loss, c cost, t minutes, T staff budget; mandatory x=1.

Data and availability: instruction,status,reason,arrival,cutoff,action,duration,outcome; freeze at triage; randomize eligible review or log propensities. All rows require observed_at, published_at, available_at, version, source and license; available_at≤decision_at.

Baseline: oldest unmatched first. Candidate: randomized cost-weighted intervention study. Advanced: doubly robust uplift + assignment.

Evaluation: timely resolutions/hour, net cost; randomized holdout; mandatory and fairness fixtures. Risk: selection bias; CTM source does not establish SFT coverage.

Economics: Illustrative only, not measured: 24-month project expenditure $125k (engineering, data, maintenance); annual operating benefit $110k net of incremental execution costs, assumed after 5 months. Driver: 1,100 extra timely resolutions × $100 net annually. ROI=(B*(24-d)/12−C)/C=+39.3%; 50% benefit=-30.3%; zero benefit=−100%; break-even annual benefit $78.9k. No double counting; actual capacity/adoption/costs unverified.

Difficulty/feasibility/publication: Medium; treatment-effect-aware operations. Difficulty medium (editorial assumption). Novelty relative to archive: Not contagion or state replay; estimates causal intervention value.

Public source starting points checked December 18, 2026:
- [DTCC matching](https://www.dtcc.com/products-and-services/trade-processing-solutions/ctm) — Matching workflow context; SFT coverage and access not established.
- [ICMA repo introduction](https://www.isma.org/market-practice-and-regulatory-policy/repo-and-collateral-markets/icma-ercc-publications/frequently-asked-questions-on-repo/1-what-is-a-repo/) — Temporary collateral use; not specific legal terms.

Licensed: settlement reference data if applicable. Permissioned: matching and randomized review outcomes; never publish records. No exact entitlement or paper-level novelty established. Tool proposals: scikit-learn, statsmodels, OR-Tools, Polars.

---

# Collateral Security Maturity Coverage Cliff
**A — Securities finance | US Treasury collateral | 89/100 | proposal only**

Decision/problem: Preposition replacements for maturing pledged securities.

H1 / preregistered proposed gate: Reduce peak coverage-shortfall ES 10% without larger carrying budget.

Mathematical design: C_jt=Σ_i q_ijt v_it(1−h_ij)1{t<m_i}+K_jt; m redemption timestamp, K settled eligible cash; minimize carry and transfer cost with coverage/inventory constraints.

Data and availability: CUSIP,maturity,coupon,lot,pledge,coverage,lead time; issue terms known before planning; no unsettled proceeds counted. All rows require observed_at, published_at, available_at, version, source and license; available_at≤decision_at.

Baseline: replace on maturity day. Candidate: time-expanded LP ladder. Advanced: robust settlement lag and redemption cash scenarios.

Evaluation: shortfall ES, cost; holiday maturity and pending proceeds. Risk: public Treasury stock not pledged inventory; contract rights differ.

Economics: Illustrative only, not measured: 24-month project expenditure $130k (engineering, data, maintenance); annual operating benefit $100k net of incremental execution costs, assumed after 6 months. Driver: $500m collateral × 2bp assumed net annual transfer/buffer cost reduction. ROI=(B*(24-d)/12−C)/C=+15.4%; 50% benefit=-42.3%; zero benefit=−100%; break-even annual benefit $86.7k. No double counting; actual capacity/adoption/costs unverified.

Difficulty/feasibility/publication: High synthetic, medium integration; asset expiry economics. Difficulty medium-high (editorial assumption). Novelty relative to archive: Prior maturity gap is financing liabilities, not collateral asset expiry.

Public source starting points checked December 18, 2026:
- [Treasury MSPD](https://fiscaldata.treasury.gov/datasets/monthly-statement-public-debt/) — CUSIP maturity and coupon schedule; November vintage updated December 4.
- [ICMA repo introduction](https://www.isma.org/market-practice-and-regulatory-policy/repo-and-collateral-markets/icma-ercc-publications/frequently-asked-questions-on-repo/1-what-is-a-repo/) — Temporary collateral use; not specific legal terms.

Licensed: bond marks and funding prices. Permissioned: encumbrances and authorized routes; never publish records. No exact entitlement or paper-level novelty established. Tool proposals: cvxpy, HiGHS, Polars, SimPy.

---

# Tiered Securities-Loan Fee Schedule Marginal Economics
**A — Securities finance | US/EU lending | 88/100 | proposal only**

Decision/problem: Optimize eligible volume subject to marginal versus all-volume rate schedules.

H1 / preregistered proposed gate: Improve modeled net contribution 5%, detect all seeded boundary errors.

Mathematical design: R(Q)=Σ_k f_k max(0,min(Q,b_k)−b_{k−1})Δ (marginal) or Q f_{k(Q)}Δ (all-volume); Q eligible balance, b thresholds, f fee, Δ year fraction; q≤available.

Data and availability: schedule,scope,volume units,tiers,rule type,effective version,balances; freeze before allocation; final realized volumes only outcome. All rows require observed_at, published_at, available_at, version, source and license; available_at≤decision_at.

Baseline: flat mean fee. Candidate: piecewise fee ledger and allocation. Advanced: stochastic-demand MILP with tier cliffs.

Evaluation: marginal contribution and exact reconciliation; boundary, all-volume drop, overlap. Risk: hypothetical structures; scope and legal approval critical.

Economics: Illustrative only, not measured: 24-month project expenditure $100k (engineering, data, maintenance); annual operating benefit $85k net of incremental execution costs, assumed after 4 months. Driver: $425m eligible balances × 2bp assumed annual contribution. ROI=(B*(24-d)/12−C)/C=+41.7%; 50% benefit=-29.2%; zero benefit=−100%; break-even annual benefit $60.0k. No double counting; actual capacity/adoption/costs unverified.

Difficulty/feasibility/publication: High synthetic; nonlinear contract economics. Difficulty medium (editorial assumption). Novelty relative to archive: Prior minimum fee assurance covers floors not volume tier marginal incentives.

Public source starting points checked December 18, 2026:
- [SEC EDGAR API](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Submission histories and XBRL; footnotes require evidence parsing.
- [ICMA repo introduction](https://www.isma.org/market-practice-and-regulatory-policy/repo-and-collateral-markets/icma-ercc-publications/frequently-asked-questions-on-repo/1-what-is-a-repo/) — Temporary collateral use; not specific legal terms.

Licensed: lending fee benchmarks. Permissioned: authorized tier schedules and balances; never publish records. No exact entitlement or paper-level novelty established. Tool proposals: Decimal, OR-Tools, Polars, Hypothesis.

---

# Stock Compensation Net Dilution versus Buyback Offset
**B — Domestic/global quantitative research | US equities | 97/100 | proposal only**

Decision/problem: Distinguish genuine net share shrinkage from employee issuance.

H1 / preregistered proposed gate: Improve next-year share growth MAE 10% over buyback yield and lagged growth.

Mathematical design: ΔS=I_emp+I_other−R+X; split-adjusted shares, I issuance, R shares repurchased, X documented adjustments/residual. Diluted weighted-average shares separate.

Data and availability: issuer,accession,period,end shares,repurchased shares,award settlement,split factor; accepted filing before next-session decision, preserve restatements. All rows require observed_at, published_at, available_at, version, source and license; available_at≤decision_at.

Baseline: buyback yield and lagged share growth. Candidate: accession-aware share bridge + panel regression. Advanced: interval issuance residual and delisted-issuer panel.

Evaluation: MAE, residual, evidence precision 98%; split and treasury retirement. Risk: SBC expense not shares; weighted-average versus endpoint distinction.

Economics: Illustrative only, not measured: 24-month project expenditure $115k (engineering, data, maintenance); annual operating benefit $125k net of incremental execution costs, assumed after 4 months. Driver: $250m monitored equity × 5bp assumed annual net decision value. ROI=(B*(24-d)/12−C)/C=+81.2%; 50% benefit=-9.4%; zero benefit=−100%; break-even annual benefit $69.0k. No double counting; actual capacity/adoption/costs unverified.

Difficulty/feasibility/publication: High; accounting and asset pricing. Difficulty medium (editorial assumption). Novelty relative to archive: ATM dilution targets external issuance, not employee compensation offset.

Public source starting points checked December 18, 2026:
- [SEC EDGAR API](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Submission histories and XBRL; footnotes require evidence parsing.

Licensed: point-in-time shares, delisted returns, corporate actions. Permissioned: optional authorized portfolio exposure; never publish records. No exact entitlement or paper-level novelty established. Tool proposals: Polars, DuckDB, statsmodels, lxml.

---

# German Unfilled Order Coverage and Industrial Revenue
**B — Domestic/global quantitative research | Germany/EU industrial equities | 96/100 | proposal only**

Decision/problem: Estimate backlog conversion rather than assume new orders become revenue.

H1 / preregistered proposed gate: Improve next-quarter revenue-growth MAE 10% beyond new orders and production.

Mathematical design: K=B/max(Y,ε); B backlog and Y turnover in compatible units or official months-of-orders; ΔB=N−F−C+u only for compatible levels, N new orders, F fulfilled, C cancellations, u residual.

Data and availability: sector,month,release,backlog,turnover,orders,price adjustment,vintage; join release time to next session; prior issuer exposures. All rows require observed_at, published_at, available_at, version, source and license; available_at≤decision_at.

Baseline: lagged orders and production. Candidate: mixed-frequency distributed lag. Advanced: state-space latent conversion residual.

Evaluation: MAE, sector holdout; incompatible units and future revisions. Risk: indices not additive; residual is not observed cancellations.

Economics: Illustrative only, not measured: 24-month project expenditure $120k (engineering, data, maintenance); annual operating benefit $100k net of incremental execution costs, assumed after 5 months. Driver: $200m monitored exposure × 5bp assumed annual decision value. ROI=(B*(24-d)/12−C)/C=+31.9%; 50% benefit=-34.0%; zero benefit=−100%; break-even annual benefit $75.8k. No double counting; actual capacity/adoption/costs unverified.

Difficulty/feasibility/publication: High public prototype; industry transmission. Difficulty medium (editorial assumption). Novelty relative to archive: US inventory and Poland procurement projects differ from backlog conversion.

Public source starting points checked December 18, 2026:
- [Destatis manufacturing](https://www.destatis.de/EN/Themes/Economic-Sectors-Enterprises/Industry-Manufacturing/_node.html) — Unfilled orders and coverage; not firm-level cancellations.
- [SEC EDGAR API](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Submission histories and XBRL; footnotes require evidence parsing.

Licensed: European historical issuer segments and prices. Permissioned: optional approved earnings scenarios; never publish records. No exact entitlement or paper-level novelty established. Tool proposals: statsmodels, PyMC, Polars.

---

# EU ETS Free Allocation Shortfall and Industrial Margin
**B — Domestic/global quantitative research | EU industrial equities/credit | 95/100 | proposal only**

Decision/problem: Measure carbon cost exposure after free allocations and uncertain allowance inventories.

H1 / preregistered proposed gate: Improve next-year EBITDA margin MAE 10% versus gross emissions, ≥98% operator-parent precision.

Mathematical design: C_s=p_s max(0,E_s−A_s−B_s); E tonnes emitted, A eligible free allowances, B usable banked allowances, p EUR/tonne; hedge/pass-through separate, unknown B bounded.

Data and availability: installation,operator,parent vintage,verified emissions,allocation,publication date,price; freeze ownership and released amounts. All rows require observed_at, published_at, available_at, version, source and license; available_at≤decision_at.

Baseline: gross emissions × carbon price. Candidate: exposure intervals and panel. Advanced: joint pass-through and stochastic production.

Evaluation: margin MAE, mapping precision, coverage; operator sale and delay. Risk: registry not hedge or allowance bank data; no forced zero inventories.

Economics: Illustrative only, not measured: 24-month project expenditure $145k (engineering, data, maintenance); annual operating benefit $105k net of incremental execution costs, assumed after 6 months. Driver: $210m monitored exposure × 5bp assumed annual net risk value. ROI=(B*(24-d)/12−C)/C=+8.6%; 50% benefit=-45.7%; zero benefit=−100%; break-even annual benefit $96.7k. No double counting; actual capacity/adoption/costs unverified.

Difficulty/feasibility/publication: Medium-high; carbon incidence. Difficulty medium-high (editorial assumption). Novelty relative to archive: Prior ETS auctions/futures carry, not firm compliance gap.

Public source starting points checked December 18, 2026:
- [EU Union Registry](https://climate.ec.europa.eu/areas-action/carbon-markets/eu-emissions-trading-system-eu-ets/union-registry_en) — Public emissions, allocation and compliance; ownership linkage needs care.

Licensed: EUA history and issuer market data. Permissioned: authorized hedge/inventory if needed; never publish records. No exact entitlement or paper-level novelty established. Tool proposals: Polars, networkx, statsmodels, cvxpy.

---

# Chile UF Mortgage Indexation Asset-Liability Gap
**B — Domestic/global quantitative research | Chile bank credit and CLP rates | 94/100 | proposal only**

Decision/problem: Separate indexed mortgage exposures and UF funding mismatch from nominal rates.

H1 / preregistered proposed gate: Improve next-quarter bank NII MAE 10% over nominal-rate model.

Mathematical design: G=A_UF−L_UF; ΔV_index≈G ΔUF/UF, A,L CLP-equivalent indexed balances. Separate principal accretion, fair value and coupon income; not NII identity.

Data and availability: bank,quarter,UF asset/liability,announced daily path,NII,curve; use monthly schedule only after publication and filing as-of. All rows require observed_at, published_at, available_at, version, source and license; available_at≤decision_at.

Baseline: nominal rates and loan growth. Candidate: indexation-aware distributed lag. Advanced: partial identification with derivatives bounds.

Evaluation: NII MAE and stress calibration; unpublished UF schedule test. Risk: hedges, repricing and accounting detail may be missing.

Economics: Illustrative only, not measured: 24-month project expenditure $130k (engineering, data, maintenance); annual operating benefit $90k net of incremental execution costs, assumed after 6 months. Driver: $180m monitoring exposure × 5bp assumed annual risk value. ROI=(B*(24-d)/12−C)/C=+3.8%; 50% benefit=-48.1%; zero benefit=−100%; break-even annual benefit $86.7k. No double counting; actual capacity/adoption/costs unverified.

Difficulty/feasibility/publication: Medium; inflation-linked balance sheet. Difficulty medium-high (editorial assumption). Novelty relative to archive: Canada renewals and J-REIT rate reset differ from UF asset/liability mismatch.

Public source starting points checked December 18, 2026:
- [Chile statistics FAQ](https://www.bcentral.cl/en/areas/statistics/faq) — UF schedule published by ninth, effective tenth through ninth of following month.
- [Chile daily indicators](https://si3.bcentral.cl/Indicadoressiete/secure/Indicadoresdiarios.aspx) — Daily UF and rates, preserve vintages.

Licensed: Chile security and curve history. Permissioned: optional approved bank exposure; never publish records. No exact entitlement or paper-level novelty established. Tool proposals: Polars, statsmodels, scipy.

---

# Japanese Cross-Shareholding Unwind and Free-Float Supply
**B — Domestic/global quantitative research | Japan equities | 93/100 | proposal only**

Decision/problem: Separate announced strategic stake reductions from realized float changes.

H1 / preregistered proposed gate: Improve next-quarter turnover MAE 10% beyond announcements, ≥98% verified edge precision.

Mathematical design: U_i=Σ_j max(0,H_ji,t−1−H_ji,t)/Float_i,t−1; H split-adjusted strategic stake, only verified disposals, ambiguous changes interval-valued.

Data and availability: issuer,holder,report,share count,classification,release,split; freeze ownership and listing universe at decision. All rows require observed_at, published_at, available_at, version, source and license; available_at≤decision_at.

Baseline: lagged turnover + announcement flag. Candidate: bitemporal ownership graph panel. Advanced: matched staggered event analysis with pretrends.

Evaluation: MAE, edge precision; merger/split/placebo. Risk: transfer/reclassification not necessarily sale.

Economics: Illustrative only, not measured: 24-month project expenditure $135k (engineering, data, maintenance); annual operating benefit $95k net of incremental execution costs, assumed after 6 months. Driver: $190m monitored exposure × 5bp assumed annual value. ROI=(B*(24-d)/12−C)/C=+5.6%; 50% benefit=-47.2%; zero benefit=−100%; break-even annual benefit $90.0k. No double counting; actual capacity/adoption/costs unverified.

Difficulty/feasibility/publication: Medium; governance/ownership microstructure. Difficulty medium-high (editorial assumption). Novelty relative to archive: Prior board independence and buyback studies are not strategic ownership divestment.

Public source starting points checked December 18, 2026:
- [JPX governance reports](https://www.jpx.co.jp/english/equities/listing/cg/01.html) — Governance reports; not complete historical ownership graphs.

Licensed: historical ownership, float, prices. Permissioned: optional approved equity exposure; never publish records. No exact entitlement or paper-level novelty established. Tool proposals: Polars, networkx, lxml, linearmodels.

---

# Municipal Tax-Equivalent Crossover Curve
**B — Domestic/global quantitative research | US munis/Treasuries | 92/100 | proposal only**

Decision/problem: Estimate mandate-specific tax-adjusted relative value with credit/call/liquidity controls.

H1 / preregistered proposed gate: Reduce cost-adjusted relative-value forecast error 10% vs nominal ratio.

Mathematical design: g(τ)=y_m−(1−τ)y_T−a; tax-exempt yield y_m, matched taxable yield y_T, effective tax τ, credit/liquidity/call adjustment a in yield units; matched risk constraints.

Data and availability: CUSIP,trade time,yield convention,call schedule,tax status,curve,bid/ask; known terms and quotes only; no future corrections. All rows require observed_at, published_at, available_at, version, source and license; available_at≤decision_at.

Baseline: nominal muni/Treasury ratio. Candidate: matched key-rate/call-adjusted curve. Advanced: robust after-tax utility optimization.

Evaluation: net yield error, tracking risk, turnover; AMT/taxable munis and call fixtures. Risk: tax rates heterogeneous; public trades not executable quotes.

Economics: Illustrative only, not measured: 24-month project expenditure $135k (engineering, data, maintenance); annual operating benefit $85k net of incremental execution costs, assumed after 6 months. Driver: $170m eligible hypothetical exposure × 5bp annual net value. ROI=(B*(24-d)/12−C)/C=-5.6%; 50% benefit=-52.8%; zero benefit=−100%; break-even annual benefit $90.0k. No double counting; actual capacity/adoption/costs unverified.

Difficulty/feasibility/publication: Medium; tax clientele segmentation. Difficulty medium-high (editorial assumption). Novelty relative to archive: Prior muni calls and insurance focus exercise/credit, not tax crossover.

Public source starting points checked December 18, 2026:
- [MSRB EMMA](https://emma.msrb.org/EmmaHelp/DiscoveringTradePrices) — Public trade prices and yields; executable quotes/bulk history separate.
- [Treasury MSPD](https://fiscaldata.treasury.gov/datasets/monthly-statement-public-debt/) — CUSIP maturity and coupon schedule; November vintage updated December 4.

Licensed: historical executable quotes and reference data. Permissioned: approved mandate tax scenarios only; never publish records. No exact entitlement or paper-level novelty established. Tool proposals: QuantLib, cvxpy, Polars.

---

# Index Dividend Futures Declaration-to-Settlement Bridge
**B — Domestic/global quantitative research | US index derivatives | 91/100 | proposal only**

Decision/problem: Distinguish realized dividend points, declared and undeclared cash flows.

H1 / preregistered proposed gate: Reduce settlement forecast MAE 10% versus seasonal baseline, no increase in hedge ES.

Mathematical design: D_T=D_realized,t+Σ_i w_it d_i; w shares/divisor exposure, d eligible remaining ordinary dividend dollars. min_x Var(D_T−x F_T)+cost with liquidity and margin bounds.

Data and availability: index members,divisor,declaration/ex-date,ordinary flag,contract calendar,quote; freeze announcement and membership as-of. All rows require observed_at, published_at, available_at, version, source and license; available_at≤decision_at.

Baseline: trailing seasonal dividend growth. Candidate: declared point bridge plus issuer hazard. Advanced: hierarchical suspension and hedge optimization.

Evaluation: settlement MAE, hedge RMSE, ES; special dividend/rebalance. Risk: membership and executable history licensing; declared dividends can change.

Economics: Illustrative only, not measured: 24-month project expenditure $145k (engineering, data, maintenance); annual operating benefit $95k net of incremental execution costs, assumed after 7 months. Driver: $190m equivalent hypothetical exposure × 5bp net annual value, depth cap. ROI=(B*(24-d)/12−C)/C=-7.2%; 50% benefit=-53.6%; zero benefit=−100%; break-even annual benefit $102.4k. No double counting; actual capacity/adoption/costs unverified.

Difficulty/feasibility/publication: Medium; dividend forecast and risk premium. Difficulty high (editorial assumption). Novelty relative to archive: Options parity used dividend inputs for borrow, not dividend risk.

Public source starting points checked December 18, 2026:
- [CME dividend futures primer](https://www.cmegroup.com/articles/2024/equity-index-dividend-futures-a-primer.html) — Dividend-point contract reference; licensed historical quotes separate.
- [SEC EDGAR API](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Submission histories and XBRL; footnotes require evidence parsing.

Licensed: licensed index constituents/divisors and futures quotes. Permissioned: approved dividend exposure and limits; never publish records. No exact entitlement or paper-level novelty established. Tool proposals: Polars, statsmodels, cvxpy, QuantLib.

---

# US Continuing-Lease Shelter Inflation Cohort Filter
**B — Domestic/global quantitative research | US inflation and rates | 90/100 | proposal only**

Decision/problem: Model rent reset/sampling lags to improve duration risk estimates.

H1 / preregistered proposed gate: Reduce six-month shelter forecast RMSE 10% versus AR and raw new-rent proxy.

Mathematical design: π_t=Σ_{k=0}^K w_k n_{t−k}+ε_t; weights nonnegative sum one, n new/renewal rent proxy; approximation not exact BLS formula.

Data and availability: reference month,first release,CPI rent/OER,proxy vintage; monthly decisions after release; freeze lag weights before holdout. All rows require observed_at, published_at, available_at, version, source and license; available_at≤decision_at.

Baseline: AR(3) and raw new-rent proxy. Candidate: nonnegative distributed lag. Advanced: latent lease-reset state-space model.

Evaluation: six-month RMSE, coverage; release delay and regime breaks. Risk: new renters not continuing renters; seasonal adjustment revisions.

Economics: Illustrative only, not measured: 24-month project expenditure $115k (engineering, data, maintenance); annual operating benefit $80k net of incremental execution costs, assumed after 5 months. Driver: $160m duration-sensitive hypothetical assets × 5bp annual decision value. ROI=(B*(24-d)/12−C)/C=+10.1%; 50% benefit=-44.9%; zero benefit=−100%; break-even annual benefit $72.6k. No double counting; actual capacity/adoption/costs unverified.

Difficulty/feasibility/publication: High conditional on proxy vintages; measurement lags. Difficulty medium (editorial assumption). Novelty relative to archive: Prior wages/services CPI studies wage transmission not housing cohorts.

Public source starting points checked December 18, 2026:
- [BLS shelter methodology](https://www.bls.gov/cpi/factsheets/owners-equivalent-rent-and-rent.htm) — Rent sampling every six months; includes continuing renters.

Licensed: licensed rental vintages and market curves. Permissioned: optional rates exposures; never publish records. No exact entitlement or paper-level novelty established. Tool proposals: scipy, statsmodels, PyMC.

---

# US Bank CRE Repricing versus Maturity Wall
**B — Domestic/global quantitative research | US regional bank credit | 89/100 | proposal only**

Decision/problem: Separate contractual resets from balloon maturities in CRE stress monitoring.

H1 / preregistered proposed gate: Improve four-quarter CRE delinquency Brier score 10% versus concentration/lagged delinquency.

Mathematical design: DSCR_s=NOI_s/(I_s+A_s); I interest, A scheduled principal service; maturity balloon separately. Exposure-weight stress with missing bucket bounds.

Data and availability: bank,quarter,release,CRE class,disclosed reset/maturity,delinquency,macro; accepted filing only; failed/merged banks retained. All rows require observed_at, published_at, available_at, version, source and license; available_at≤decision_at.

Baseline: CRE/assets and historic delinquency. Candidate: interval stress features + logistic panel. Advanced: hierarchical competing-risk refinancing.

Evaluation: Brier, calibration, tail recall; missing maturities and failed banks. Risk: aggregate Call Reports lack loan terms/NOI; do not infer exact maturity.

Economics: Illustrative only, not measured: 24-month project expenditure $150k (engineering, data, maintenance); annual operating benefit $95k net of incremental execution costs, assumed after 7 months. Driver: $190m hypothetical bank exposure × 5bp assumed annual risk value. ROI=(B*(24-d)/12−C)/C=-10.3%; 50% benefit=-55.1%; zero benefit=−100%; break-even annual benefit $105.9k. No double counting; actual capacity/adoption/costs unverified.

Difficulty/feasibility/publication: Medium-low until detailed data; credit transmission. Difficulty high (editorial assumption). Novelty relative to archive: Prior deposit beta and CMBS focus funding and securities, not loan reset vs maturity.

Public source starting points checked December 18, 2026:
- [FDIC BankFind](https://banks.data.fdic.gov/bankfind-suite/financialreporting) — Quarterly bank financial data; detailed loan terms not established.
- [SEC EDGAR API](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Submission histories and XBRL; footnotes require evidence parsing.

Licensed: bank spreads and loan histories. Permissioned: approved loan terms if needed; never publish records. No exact entitlement or paper-level novelty established. Tool proposals: Polars, statsmodels, PyMC.

---

# BIS Effective FX Weight Vintage Import-Cost Exposure
**B — Domestic/global quantitative research | Multi-country including EM | 88/100 | proposal only**

Decision/problem: Estimate import-cost FX exposure using predetermined import weights.

H1 / preregistered proposed gate: Reduce six-month producer-price RMSE 10% versus broad NEER and lagged inflation.

Mathematical design: z_ct=Σ_j w_cj,v(t) Δlog(e_cjt); e local currency per partner currency, w latest available import weights ≥0 sum one; sign-consistent comparator; distributed pass-through lag.

Data and availability: country,partner,weight vintage/release,FX,producer price release; prohibit weights based on future trade years; country holdout. All rows require observed_at, published_at, available_at, version, source and license; available_at≤decision_at.

Baseline: published NEER + AR. Candidate: frozen-weight panel distributed lag. Advanced: hierarchical time-varying pass-through with weight uncertainty.

Evaluation: RMSE, sign stability, country holdout; future weight and inverted FX tests. Risk: BIS weights reflect competition not importer-specific exposure; archived weights may be missing.

Economics: Illustrative only, not measured: 24-month project expenditure $120k (engineering, data, maintenance); annual operating benefit $75k net of incremental execution costs, assumed after 5 months. Driver: $150m hypothetical monitoring exposure × 5bp annual net value. ROI=(B*(24-d)/12−C)/C=-1.0%; 50% benefit=-50.5%; zero benefit=−100%; break-even annual benefit $75.8k. No double counting; actual capacity/adoption/costs unverified.

Difficulty/feasibility/publication: High public monitoring, vintage conditional; measurement error. Difficulty medium (editorial assumption). Novelty relative to archive: Trade shocks and portfolio FX hedge differ from vintage-weighted import-cost exposure.

Public source starting points checked December 18, 2026:
- [BIS effective rates](https://data.bis.org/topics/EER?m=6%257) — Trade-weighted nominal and real FX rates; weights vary over time.
- [BIS release calendar](https://data.bis.org/release-calendar?m=2642) — December 17 release lists November monthly and December 14 daily effective FX data.

Licensed: archived import weights/FX and tradable quotes. Permissioned: optional cross-country risk budgets; never publish records. No exact entitlement or paper-level novelty established. Tool proposals: Polars, statsmodels, PyMC.
