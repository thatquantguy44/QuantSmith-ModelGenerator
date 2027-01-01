# Full report — Batch 28
Hypotheses, not evidence. All economics illustrative. Every record carries observed_at, published_at, ingested_at, available_at=max(publication/authorized receipt, ingestion delay), source_version, source_hash, rights_class and UTC decision_time. Enforce available_at <= decision_time; unknown publication time => quarantine or conservative next-session availability, never observation-date substitution. Train transforms on training rows only; preserve expired/delisted/terminated instruments and revision versions.

## 01 — Open repo asymmetric notice-option pricing
Category: A — Securities finance; US/UK repo; score 93/100.

Problem/decision: Choose open versus overnight funding where either side may terminate with contract-specific notice; stated rates alone omit replacement risk.

Hypothesis/go threshold: 5% lower realized or defensibly replayed all-in funding cost; no extra missed cash needs. Null: no material improvement over feasible baseline or any hard constraint violation.

Mathematics: min_a E[sum_t N_t r_at Δ_t + k_t 1{replacement_t} + p_t shortfall_t]; a∈approved open/overnight offers; N cash, r rate, Δ year fraction, k replacement friction, p shortage penalty. Notice rights and cash limits hard.

Baseline: Cheapest quoted rate. Candidate: Competing-risk termination hazard plus cash-ladder simulation. Advanced: Two-sided optimal stopping with notice periods and correlated replacement rates.

Input contract: trade_id, notice_days_by_party, quote_at, termination_notice_at, cash_due_at, replacement_rate. Timing: Decide before acceptance; notices only after actual receipt, use matched historical open/overnight quotes. Leakage/survivorship risks: Informative termination; counterfactual quote selection; do not infer absent notice as perpetual maturity.

1. Public first: public ICMA open-repo conventions and OFR rates; no transaction notice data. Verified source pages (not datasets downloaded):
- https://www.isma.org/market-practice-and-regulatory-policy/repo-and-collateral-markets/icma-ercc-publications/frequently-asked-questions-on-repo/12-what-is-an-open-repo/
- https://www.financialresearch.gov/short-term-funding-monitor/datasets/repo/
- https://www.financialresearch.gov/short-term-funding-monitor/documentation/
2. Licensed: licensed tenor quotes. Obtain written research and retention rights; no redistribution.
3. Permissioned: permissioned notices, cash obligations and contract terms. No actual records or identifiers in public repo. Verify granular availability, historical vintages and licensing before use.

Illustrative, undiscounted 24-month project ROI only: budget $145k (development/data/maintenance), annual net benefit $100k after direct execution friction, launch delay 7 months, driver $500m average eligible funding × 2 bp net annual improvement. ROI=(B*(24-d)/12-C)/C=-2.3%; at 50% benefit -51.1%; zero benefit −100%; annual break-even $102.4k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.

Feasibility: Funding desk advisory; high difficulty; live data blocked. Publication contribution: Contractual termination optionality and empirical funding duration. Novelty screen: Termination optionality distinct from fixed-term break fees and quote validity.

---
## 02 — Collateral FX payment-versus-payment principal window
Category: A — Securities finance; Global cross-currency SFT; score 92/100.

Problem/decision: Choose authorized FX settlement route for cash collateral conversions; replacement cost is not the same as full principal at risk.

Hypothesis/go threshold: 15% lower exposure dollar-hours at ≤2% execution-cost increase; zero unauthorized routes. Null: no material improvement over feasible baseline or any hard constraint violation.

Mathematics: min_x sum_j x_j(c_j+λ E[∫ P_j(t)dt]); x binary, one route per eligible conversion, P unsettled paid principal after irrevocable outflow before receipt, c execution fee; deadlines, currencies and liquidity constraints.

Baseline: Cheapest eligible FX route. Candidate: Timestamped principal-exposure ledger and route comparison. Advanced: Scenario network flow with settlement delays and currency-specific PvP eligibility.

Input contract: conversion_id, currency_pair, route, irrevocable_pay_at, final_receipt_at, amount, fee. Timing: Decision before instruction cutoff; final receipts are labels, not features. Leakage/survivorship risks: Using instruction time as finality; assuming all pairs PvP eligible; matched sample selection.

1. Public first: BIS article explains principal settlement risk; not SFT-level logs. Verified source pages (not datasets downloaded):
- https://www.bis.org/publications/qr-202212/fx-settlement-risk-unsettled-issue
2. Licensed: licensed FX execution and settlement fee schedules. Obtain written research and retention rights; no redistribution.
3. Permissioned: permissioned payment finality records and legal route eligibility. No actual records or identifiers in public repo. Verify granular availability, historical vintages and licensing before use.

Illustrative, undiscounted 24-month project ROI only: budget $140k (development/data/maintenance), annual net benefit $90k after direct execution friction, launch delay 7 months, driver $450m annual eligible conversions × 2 bp net avoided cost. ROI=(B*(24-d)/12-C)/C=-8.9%; at 50% benefit -54.5%; zero benefit −100%; annual break-even $98.8k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.

Feasibility: Read-only risk monitor; high difficulty; contract approval required. Publication contribution: Settlement principal risk versus mark-to-market risk. Novelty screen: Different from collateral FX hedge: principal exchange settlement risk.

---
## 03 — Securities-loan package cross-subsidy frontier
Category: A — Securities finance; US equities lending; score 91/100.

Problem/decision: Evaluate all-or-none multi-security packages rather than independent fees; a seemingly attractive leg can hide negative total economics.

Hypothesis/go threshold: 5% higher net package contribution at same fill rate (within 2 pp), zero capacity violations. Null: no material improvement over feasible baseline or any hard constraint violation.

Mathematics: max_x sum_b x_b[Σ_i q_bi(f_bi-c_i)T_bi - K_b]; x_b∈{0,1}, Σ_b q_bi x_b≤I_i, approved package terms, exposure limits; q shares valued consistently, f and c annual dollar contribution per share, T years, K package fixed cost.

Baseline: Accept highest standalone fee opportunities. Candidate: Set-packing MILP on feasible quoted bundles. Advanced: Robust combinatorial bidding with correlated acceptance and opportunity costs.

Input contract: package_id, leg_security, quantity, fee, quote_at, indivisible_flag, eligible_inventory, acceptance. Timing: Freeze simultaneous quote menu before award; retain rejected packages. Leakage/survivorship risks: Only winning packages observed; invented independent leg fills; selection bias.

1. Public first: ICMA SFT definitions and licensed vendor documentation provide context only. Verified source pages (not datasets downloaded):
- https://www.spglobal.com/market-intelligence/en/solutions/products/securities-finance
- https://doi.org/10.1093/rof/rfae033
2. Licensed: licensed fees and reference prices. Obtain written research and retention rights; no redistribution.
3. Permissioned: permissioned complete bundle offers, eligibility, rejected quotes. No actual records or identifiers in public repo. Verify granular availability, historical vintages and licensing before use.

Illustrative, undiscounted 24-month project ROI only: budget $150k (development/data/maintenance), annual net benefit $110k after direct execution friction, launch delay 7 months, driver $550m average eligible loan exposure × 2 bp net annual value. ROI=(B*(24-d)/12-C)/C=3.9%; at 50% benefit -48.1%; zero benefit −100%; annual break-even $105.9k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.

Feasibility: High difficulty; synthetic optimization feasible. Publication contribution: Combinatorial allocation with nonseparable fee offers. Novelty screen: Not exclusive mandate valuation or volume-tier pricing: indivisible multi-name package economics.

---
## 04 — Asynchronous collateral close-to-close margin basis
Category: A — Securities finance; US/Asia cross-border repo; score 89/100.

Problem/decision: Distinguish genuine collateral deterioration from marks taken at different local closes; provide a synchronized diagnostic without overriding required official marks.

Hypothesis/go threshold: 10% lower synchronized mark MAE and 20% fewer false diagnostic alerts; no official margin suppression. Null: no material improvement over feasible baseline or any hard constraint violation.

Mathematics: V*_t=Σ_i q_i P_i(t_i) FX_i(t_i)(1-h_i)(1+β_i r_proxy(t_i,t)); q units, prices local, FX base per local, h haircut; proxy return estimated only from past overlaps; uncertainty bands and official margin remain authoritative.

Baseline: Carry last official marks unchanged. Candidate: As-of proxy-adjusted valuation interval. Advanced: State-space asynchronous observation filter with regime-specific uncertainty.

Input contract: instrument_id, close_ts, price, FX_ts, proxy_ticks, official_mark_at, collateral_qty. Timing: Compute at scheduled review; use only then-observed proxy prices, next common mark for labels. Leakage/survivorship risks: Future market close leakage; stale FX; proxy hedge error during holidays.

1. Public first: OFR collateral/tenor context; no synchronized instrument prices. Verified source pages (not datasets downloaded):
- https://www.financialresearch.gov/short-term-funding-monitor/datasets/repo/
- https://doi.org/10.1093/rof/rfae033
2. Licensed: licensed timestamped prices, FX and proxies. Obtain written research and retention rights; no redistribution.
3. Permissioned: permissioned official marks and alert adjudication. No actual records or identifiers in public repo. Verify granular availability, historical vintages and licensing before use.

Illustrative, undiscounted 24-month project ROI only: budget $120k (development/data/maintenance), annual net benefit $90k after direct execution friction, launch delay 5 months, driver 900 avoided reviews × $100. ROI=(B*(24-d)/12-C)/C=18.8%; at 50% benefit -40.6%; zero benefit −100%; annual break-even $75.8k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.

Feasibility: Medium-high difficulty; diagnostic only. Publication contribution: Asynchronous collateral measurement error. Novelty screen: Distinguish stale-mark quarantine from predictable asynchronous market-close basis.

---
## 05 — Amortizing agency MBS loan fee base
Category: A — Securities finance; US agency MBS securities lending; score 96/100.

Problem/decision: Avoid persistent loan-fee errors when face value amortizes; factor publication and contractual effective date differ.

Hypothesis/go threshold: 100% seeded convention errors caught and ≥25% lower adjudicated absolute fee error; cent-level reconciliation. Null: no material improvement over feasible baseline or any hard constraint violation.

Mathematics: Fee=Σ_d q_original F_{v(d)} P_d/100 × f_d Δ_d; F authorized pool factor, P price per 100 current par, f annual fee, Δ day count; alternative face-value terms explicit; no double factor or retroactive use absent authorization.

Baseline: Static original face fee base. Candidate: Decimal factor-vintage accrual ledger. Advanced: Independent cashflow replay with factor-correction reconciliation.

Input contract: pool_id, original_face, factor_version, published_at, effective_date, quote_basis, fee, accrual_basis. Timing: At daily billing estimate use approved known factor; later corrections separately versioned. Leakage/survivorship risks: Latest factor backfill; price already factor adjusted; missing zero-balance pools.

1. Public first: Fannie Mae PoolTalk documents current and historical pool factors. Verified source pages (not datasets downloaded):
- https://capitalmarkets.fanniemae.com/mortgage-backed-securities/mbs-contact-information
2. Licensed: licensed current-par prices and bond master. Obtain written research and retention rights; no redistribution.
3. Permissioned: permissioned loan fee terms and actual billing adjustments. No actual records or identifiers in public repo. Verify granular availability, historical vintages and licensing before use.

Illustrative, undiscounted 24-month project ROI only: budget $100k (development/data/maintenance), annual net benefit $120k after direct execution friction, launch delay 4 months, driver 800 avoided adjustments × $150. ROI=(B*(24-d)/12-C)/C=100.0%; at 50% benefit 0.0%; zero benefit −100%; annual break-even $60.0k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.

Feasibility: Medium difficulty; high synthetic prototype feasibility. Publication contribution: Temporal financial measurement and amortizing loan revenue. Novelty screen: Prior MBS factor shock concerns margin; this concerns amortizing loan fee base and billing.

---
## 06 — BOJ SLF consecutive-use ceiling and scarcity
Category: A — Securities finance; Japan government bond repo; score 95/100.

Problem/decision: Facility usage can stop because eligibility is exhausted rather than because collateral scarcity abates.

Hypothesis/go threshold: 10% lower five-session pinball loss; stable across issue holdouts; no causal claim absent identification. Null: no material improvement over feasible baseline or any hard constraint violation.

Mathematics: Qτ(specialness_{i,t+5}|X)=α_i+β max(0,n_it-L_it+1)+γX; n observed consecutive issue-use proxy, L published cap, X prior scarcity and issue controls; actual counterparty eligibility unobserved; use bounds and exceptions.

Baseline: Lagged specialness and aggregate SLF amount. Candidate: Policy-versioned panel quantile model. Advanced: Latent counterparty eligibility model with interval bounds and regime holdouts.

Input contract: issue_id, public_operation_date, accepted_qty, rule_version, publication_ts, specific_repo_rate. Timing: Daily after BOJ result publication; rule changes from published effective dates; unknown issue user counts bounded. Leakage/survivorship risks: Treating public issue run as individual participant run; policy endogeneity; exempt rolls.

1. Public first: BOJ publishes issue-level SLF results and July 2026 operation outline. Verified source pages (not datasets downloaded):
- https://www.boj.or.jp/en/statistics/boj/fm/ope/d_release/slf/index.htm
- https://www.boj.or.jp/en/mopo/measures/mkt_ope/ope_b/opetori11.htm
2. Licensed: licensed JGB specific repo and GC rates. Obtain written research and retention rights; no redistribution.
3. Permissioned: permissioned facility-eligibility histories if ever accessible. No actual records or identifiers in public repo. Verify granular availability, historical vintages and licensing before use.

Illustrative, undiscounted 24-month project ROI only: budget $125k (development/data/maintenance), annual net benefit $100k after direct execution friction, launch delay 6 months, driver $500m monitored eligible funding × 2 bp assumed annual decision value. ROI=(B*(24-d)/12-C)/C=20.0%; at 50% benefit -40.0%; zero benefit −100%; annual break-even $83.3k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.

Feasibility: Medium-high difficulty; public structural monitor feasible. Publication contribution: Censored facility demand under administrative eligibility. Novelty screen: Different from SOMA extension persistence: explicit administrative consecutive-use cap.

---
## 07 — Shared collateral liquidation depth budget
Category: A — Securities finance; US corporate bond repo; score 88/100.

Problem/decision: Independent counterparty closeout estimates can double count available market depth during common stress.

Hypothesis/go threshold: 10% lower stressed closeout loss forecast MAE with zero aggregate depth violations. Null: no material improvement over feasible baseline or any hard constraint violation.

Mathematics: min_{q_it} Σ_i,t (spread_i q_it+η_i q_it²/D_it)+Σ_i penalty_i residual_i; q sales in scenario, D executable depth, Σ_counterparty q_it≤D_it, residual inventory conservation and approved liquidation windows.

Baseline: Independent per-netting-set liquidation haircut. Candidate: Joint convex liquidation optimizer. Advanced: Distributionally robust correlated default and market-depth stress.

Input contract: scenario_id, bond_id, depth_bucket, holdings_by_netting_set, liquidation_deadline, spread, recovery. Timing: Stress decision before scenario; realized trades only labels; no sharing private records. Leakage/survivorship risks: Survivorship of liquid issues; double-counting dealer quotes; unrealizable fills.

1. Public first: FINRA TRACE public trade context and securities financing liquidity literature; trades not quotes. Verified source pages (not datasets downloaded):
- https://syndication.finra.org/content/what-trace-and-how-can-it-help-me
- https://doi.org/10.1093/rof/rfae033
2. Licensed: licensed executable bond depth/quotes. Obtain written research and retention rights; no redistribution.
3. Permissioned: permissioned synthetic or approved aggregate collateral closeout quantities. No actual records or identifiers in public repo. Verify granular availability, historical vintages and licensing before use.

Illustrative, undiscounted 24-month project ROI only: budget $165k (development/data/maintenance), annual net benefit $85k after direct execution friction, launch delay 8 months, driver $425m stressed monitored exposure × 2 bp assumed annual value. ROI=(B*(24-d)/12-C)/C=-31.3%; at 50% benefit -65.7%; zero benefit −100%; annual break-even $123.8k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.

Feasibility: High difficulty; risk scenario engine only. Publication contribution: Endogenous market-depth scarcity under simultaneous liquidations. Novelty screen: Extends closeout valuation dispersion to shared competing liquidation capacity; not independent WWR.

---
## 08 — Loaned bond consent-fee entitlement reconciliation
Category: A — Securities finance; US corporate bond lending; score 94/100.

Problem/decision: Consent solicitations can create conditional fees payable only when eligibility and valid consent are established; a loan position alone is insufficient.

Hypothesis/go threshold: 100% seeded unauthorized claims rejected; 25% fewer false entitlement breaks. Null: no material improvement over feasible baseline or any hard constraint violation.

Mathematics: E_i=q_i a_i f_i J_i−d_i; q eligible face amount, a fee per unit convention, f FX if needed, J confirmed contractual/consent condition, d confirmed payment; ambiguous J yields interval not payable assertion.

Baseline: Position × announced fee. Candidate: Evidence-linked conditional claim ledger. Advanced: Three-valued logic verifier for amendments, deadlines and revocations.

Input contract: bond_id, solicitation_version, record_date, consent_deadline, eligible_face, fee_basis, confirmed_consent_at, cash_received. Timing: At entitlement review use contemporaneous solicitation and authorized consent status; later payments only labels. Leakage/survivorship risks: Assuming lender receives issuer fee automatically; revoked consent; post-deadline amendments.

1. Public first: EDGAR issuer filing search for publicly disclosed solicitations; no guarantee complete coverage. Verified source pages (not datasets downloaded):
- https://www.sec.gov/search-filings/edgar-application-programming-interfaces
2. Licensed: licensed corporate-action notifications and bond terms. Obtain written research and retention rights; no redistribution.
3. Permissioned: permissioned loan agreement, owner authorization, consent confirmations. No actual records or identifiers in public repo. Verify granular availability, historical vintages and licensing before use.

Illustrative, undiscounted 24-month project ROI only: budget $105k (development/data/maintenance), annual net benefit $100k after direct execution friction, launch delay 4 months, driver 800 avoided reviews × $125. ROI=(B*(24-d)/12-C)/C=58.7%; at 50% benefit -20.6%; zero benefit −100%; annual break-even $63.0k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.

Feasibility: Medium difficulty; synthetic prototype feasible. Publication contribution: Contract-contingent entitlement verification. Novelty screen: Unlike tender fulfillment or spin-off ledger: contingent bond consent consideration.

---
## 09 — Repo outstanding-to-turnover dwell-time bounds
Category: A — Securities finance; European repo; score 90/100.

Problem/decision: High turnover may reflect short duration rather than increased outstanding financing; stock/flow ratio needs matched populations and time averages.

Hypothesis/go threshold: 90% synthetic interval coverage and 10% better interval score than naive ratio; no marketwide point estimate when scopes differ. Null: no material improvement over feasible baseline or any hard constraint violation.

Mathematics: Under stationarity and matched entry flow V, mean notional-weighted dwell D=E[S]/E[V]; with S∈[S_L,S_U], V∈[V_L,V_U], D∈[S_L/V_U,S_U/V_L]; V>0; adjust for both-side counting, open trades and sample scope.

Baseline: Raw snapshot stock/average turnover ratio. Candidate: Interval Little-law accounting with coverage flags. Advanced: Renewal model with nonstationarity and tenor-specific censoring.

Input contract: sample_id, snapshot_date, stock, flow_window, entry_turnover, side_basis, release_date, tenor. Timing: Semiannual after survey publication; snapshot is not average stock; stress alternative bounds. Leakage/survivorship risks: Double-counted repos, unmatched sample, estimated turnover, renewal counted as new entry.

1. Public first: ICMA survey October 13 2026 reports outstanding stock; pulse reports estimated turnover; December observation not yet verified. Verified source pages (not datasets downloaded):
- https://www.isma.org/market-practice-and-regulatory-policy/repo-and-collateral-markets/market-data/icma-european-repo-market-survey/
- https://www.isma.org/market-practice-and-regulatory-policy/repo-and-collateral-markets/icma-ercc-publications/icma-ercc-repo-market-pulse/
2. Licensed: licensed matched trade and outstanding series. Obtain written research and retention rights; no redistribution.
3. Permissioned: permissioned matched turnover and daily stock snapshots. No actual records or identifiers in public repo. Verify granular availability, historical vintages and licensing before use.

Illustrative, undiscounted 24-month project ROI only: budget $105k (development/data/maintenance), annual net benefit $70k after direct execution friction, launch delay 5 months, driver 700 capacity reviews × $100. ROI=(B*(24-d)/12-C)/C=5.6%; at 50% benefit -47.2%; zero benefit −100%; annual break-even $66.3k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.

Feasibility: Medium difficulty; public methodology prototype, point estimate blocked. Publication contribution: Partial identification of funding turnover and duration. Novelty screen: Not cleared migration: stock-flow residence time and turnover measurement.

---
## 10 — Concurrent SFT RFQ credit reservation races
Category: A — Securities finance; US repo and stock loan; score 97/100.

Problem/decision: Simultaneous firm quote commitments may individually pass credit checks but collectively exceed an approved limit; reserve exposure until quote expires or is accepted.

Hypothesis/go threshold: Zero seeded limit overshoots; 20% fewer false rejections at no increased actual limit breaches; synthetic p99 <100 ms target. Null: no material improvement over feasible baseline or any hard constraint violation.

Mathematics: E_c(t)+Σ_j R_j(t)≤L_c(t); R_j≥0 contingent incremental exposure under approved conservative scenario; atomic reserve/release/convert, no netting without authorization; optimize accepted net contribution subject to limits.

Baseline: Independent pre-trade snapshot check. Candidate: Serializable reservation state machine and race replay. Advanced: SMT concurrency model plus opportunity-cost admission policy.

Input contract: credit_scope, quote_id, expiry_ts, exposure_delta, reservation_status, event_version, limit_version. Timing: At firm commitment, atomic limit and reservation snapshot; release only confirmed expiry/cancel. Leakage/survivorship risks: Counting accepted trades and reserved quote twice; out-of-order acknowledgements; quote cancellation not final.

1. Public first: ICMA institutional repo background and Federal Reserve intermediary study; no quote logs. Verified source pages (not datasets downloaded):
- https://www.isma.org/market-practice-and-regulatory-policy/repo-and-collateral-markets/icma-ercc-publications/frequently-asked-questions-on-repo/12-what-is-an-open-repo/
- https://www.federalreserve.gov/econres/notes/feds-notes/the-12-trillion-u-s-repo-market-evidence-from-a-novel-panel-of-intermediaries-20250711.html
2. Licensed: licensed market quote context optional. Obtain written research and retention rights; no redistribution.
3. Permissioned: permissioned credit policy and lifecycle records; synthetic first. No actual records or identifiers in public repo. Verify granular availability, historical vintages and licensing before use.

Illustrative, undiscounted 24-month project ROI only: budget $105k (development/data/maintenance), annual net benefit $125k after direct execution friction, launch delay 4 months, driver 1,000 avoided false reviews × $125. ROI=(B*(24-d)/12-C)/C=98.4%; at 50% benefit -0.8%; zero benefit −100%; annual break-even $63.0k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.

Feasibility: Medium difficulty; high synthetic feasibility. Publication contribution: Concurrency-safe financial limit enforcement. Novelty screen: Prior double-pledge tracks inventory, prior credit-line optimization allocates limits; this is atomic concurrent contingent credit commitment.

---
## 11 — Asset retirement obligation discount-rate unwind
Category: B — Domestic/global quant; US energy and industrial credit; score 97/100.

Problem/decision: Reported decommissioning liability changes mix accretion, revisions and cash settlement; extract genuine future cash burden for credit analysis.

Hypothesis/go threshold: 10% lower next-year cash settlement MAE; ≥98% audited extraction precision, ≥60% issuer coverage. Null: no material improvement over feasible baseline or any hard constraint violation.

Mathematics: A_t=A_{t−1}+Acc_t+New_t+Rev_t−Cash_t+u_t; A liability, Acc accretion, New new obligations, Rev estimate revisions, Cash settlements, u unexplained residual. Forecast cash with nonnegative hazard weights; liability is not undiscounted cash.

Baseline: Lagged total ARO and capital expenditure. Candidate: Accession-aware liability bridge and panel regression. Advanced: Interval cashflow model with vintage discount and timing uncertainty.

Input contract: CIK, accession, ARO rollforward items, forecast horizon, cash settlement, filing_acceptance. Timing: At filing dissemination; original filings not restated retrospectively; targets from future filings. Leakage/survivorship risks: Mergers, disposals, classification changes and missing closed issuers; accretion not cash.

1. Public first: SEC EDGAR disclosures and XBRL; footnotes needed. Verified source pages (not datasets downloaded):
- https://www.sec.gov/search-filings/edgar-application-programming-interfaces
2. Licensed: licensed historical bond spreads and issuer mapping. Obtain written research and retention rights; no redistribution.
3. Permissioned: permissioned analyst adjudication, optional portfolio limits. No actual records or identifiers in public repo. Verify granular availability, historical vintages and licensing before use.

Illustrative, undiscounted 24-month project ROI only: budget $115k (development/data/maintenance), annual net benefit $125k after direct execution friction, launch delay 4 months, driver $250m monitored credit exposure × 5 bp assumed annual decision value. ROI=(B*(24-d)/12-C)/C=81.2%; at 50% benefit -9.4%; zero benefit −100%; annual break-even $69.0k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.

Feasibility: Medium difficulty; public disclosure prototype high feasibility. Publication contribution: Environmental liability cash-flow transmission to credit. Novelty screen: Distinct from IAS29, supplier finance and lease escalation: discounted decommissioning obligations.

---
## 12 — Korea contract-asset conversion and cash realization
Category: B — Domestic/global quant; Korean industrial equities; score 95/100.

Problem/decision: Revenue recognized ahead of unconditional billing can create contract assets; reported backlog or revenue alone may miss cash realization risk.

Hypothesis/go threshold: 10% lower next-four-quarter cash conversion MAE; 98% evidence precision. Null: no material improvement over feasible baseline or any hard constraint violation.

Mathematics: CA_t=CA_{t−1}+U_t−B_t−I_t+u_t; CA contract assets, U unbilled earned revenue, B transfers to receivables, I impairment, u other changes; cash target separate; B≥0 when observable.

Baseline: Lagged revenue and receivables growth. Candidate: Evidence-backed contract-asset bridge and panel model. Advanced: Competing conversion/impairment hazards with partial identification.

Input contract: corp_code, disclosure_receipt, contract_asset, transfers, impairment, cashflow, consolidated_scope. Timing: After original DART disclosure; use original receipt, not regenerated bulk snapshot. Leakage/survivorship risks: Revisions; confusing billing with cash; survivorship of contractors; KRW units.

1. Public first: OpenDART original XML and financial statements; detailed rollforwards may be unavailable. Verified source pages (not datasets downloaded):
- https://engopendart.fss.or.kr/intro/main.do
2. Licensed: licensed equity returns and historical issuer master. Obtain written research and retention rights; no redistribution.
3. Permissioned: permissioned analyst labeled footnotes. No actual records or identifiers in public repo. Verify granular availability, historical vintages and licensing before use.

Illustrative, undiscounted 24-month project ROI only: budget $120k (development/data/maintenance), annual net benefit $110k after direct execution friction, launch delay 5 months, driver $220m monitored exposure × 5 bp. ROI=(B*(24-d)/12-C)/C=45.1%; at 50% benefit -27.4%; zero benefit −100%; annual break-even $75.8k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.

Feasibility: Medium difficulty; public extraction prototype feasible. Publication contribution: Revenue recognition versus cash realization in project industries. Novelty screen: Unlike German backlog conversion: earned but not unconditionally billable revenue.

---
## 13 — US employer formation cohort and small-business credit
Category: B — Domestic/global quant; US macro and regional banks; score 94/100.

Problem/decision: Business applications may not convert into employers; high-propensity and wage-planned cohorts may improve future credit-demand forecasts.

Hypothesis/go threshold: 10% lower next-four-quarter employer formation RMSE; secondary bank credit MAE improvement preregistered. Null: no material improvement over feasible baseline or any hard constraint violation.

Mathematics: F_t=Σ_k A_{t−k}p_k+u_t; A applications, F realized employer formations, p_k≥0, Σp≤1 over horizon; separate high-propensity subgroup without double counting; future bank loan growth panel y=α+β Fhat+γX.

Baseline: Total applications and lagged lending growth. Candidate: Constrained cohort conversion regression. Advanced: Hierarchical nowcast with vintage and composition uncertainty.

Input contract: region, NAICS, application_cohort, subtype, release_date, realized_formation, loan_growth. Timing: Monthly at actual Census release; projected formations are baseline features not realized labels. Leakage/survivorship risks: Revised seasonal factors; cohort labels mature after holdout; overlapping high-propensity categories.

1. Public first: Census BFS publishes applications and 4/8-quarter formation series. Verified source pages (not datasets downloaded):
- https://www.census.gov/data/tables/time-series/econ/bfs/business-formation-statistics.html
2. Licensed: licensed regional bank equity and credit data. Obtain written research and retention rights; no redistribution.
3. Permissioned: permissioned analyst exposure mappings. No actual records or identifiers in public repo. Verify granular availability, historical vintages and licensing before use.

Illustrative, undiscounted 24-month project ROI only: budget $100k (development/data/maintenance), annual net benefit $90k after direct execution friction, launch delay 4 months, driver $180m monitored bank exposure × 5 bp. ROI=(B*(24-d)/12-C)/C=50.0%; at 50% benefit -25.0%; zero benefit −100%; annual break-even $60.0k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.

Feasibility: Medium difficulty; high public research feasibility. Publication contribution: Business entry composition and regional credit transmission. Novelty screen: Unlike approvals-to-construction: conversion into employer firms and credit demand.

---
## 14 — JGB liquidity-enhancement auction off-the-run liquidity
Category: B — Domestic/global quant; Japan rates; score 93/100.

Problem/decision: Additional supply via liquidity-enhancement auctions may change cash-bond liquidity independently of outright yield direction.

Hypothesis/go threshold: 10% lower five-session spread MAE; causal interpretation requires pretrend and allocation identification. Null: no material improvement over feasible baseline or any hard constraint violation.

Mathematics: Δliq_{i,t+h}=α_i+δ_t+β A_i/Float_i+γX_i+ε; A awarded face after result, Float pre-event outstanding, liq executable spread or price-impact measure; matched nonawarded eligible controls, pre-event weights fixed.

Baseline: Age, duration and lagged liquidity. Candidate: Matched event panel and local projections. Advanced: Selection-adjusted auction allocation model and placebo maturity buckets.

Input contract: JGB_issue, auction_bucket, announced_size, awarded_face, result_ts, float, bid_ask. Timing: Decision after auction result for next session; no future allocations in pre-event strategy. Leakage/survivorship risks: Endogenous targeting of illiquid bonds; missing quote days; future float.

1. Public first: Japan MOF December 14 meeting minutes discuss Q1 2027 liquidity enhancement auction sizes; proposed, not realized. Verified source pages (not datasets downloaded):
- https://www.mof.go.jp/english/about_mof/councils/jgbsp/pd-122nd.html
2. Licensed: licensed issue-level prices, quotes, float histories. Obtain written research and retention rights; no redistribution.
3. Permissioned: permissioned execution cost estimates optional. No actual records or identifiers in public repo. Verify granular availability, historical vintages and licensing before use.

Illustrative, undiscounted 24-month project ROI only: budget $135k (development/data/maintenance), annual net benefit $90k after direct execution friction, launch delay 6 months, driver $450m annual bond turnover × 2 bp. ROI=(B*(24-d)/12-C)/C=0.0%; at 50% benefit -50.0%; zero benefit −100%; annual break-even $90.0k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.

Feasibility: High difficulty; market-data dependent. Publication contribution: Targeted sovereign issuance and secondary liquidity. Novelty screen: Not Treasury reopening specialness: Japanese cash-bond liquidity and duration hedge execution.

---
## 15 — US refinery capacity denominator and product-yield risk
Category: B — Domestic/global quant; US energy commodities and equities; score 92/100.

Problem/decision: Utilization can rise while physical output falls if capacity shrinks; product yields vary with slate.

Hypothesis/go threshold: 10% lower four-week distillate output MAE; secondary crack hedge only after cost test. Null: no material improvement over feasible baseline or any hard constraint violation.

Mathematics: Q_{p,t}=K_t u_t y_{p,t}; K operable capacity barrels/day, u comparable utilization, y product yield; account for processing gains, product aggregation and unit conversions, no forced sum-to-one; forecast product supply.

Baseline: Utilization-only seasonal regression. Candidate: Capacity × utilization × yield bridge. Advanced: Hierarchical PADD state-space yield and maintenance scenarios.

Input contract: PADD, capacity_vintage, utilization, input_bpd, product_output, publication_ts. Timing: At EIA weekly release; capacity vintage frozen; no future maintenance reports. Leakage/survivorship risks: Latest capacity denominator, future output, processing gain mishandling.

1. Public first: EIA Oct 22 analysis notes high 2026 utilization despite lower capacity; WPSR inputs and production. Verified source pages (not datasets downloaded):
- https://www.eia.gov/petroleum/supply/weekly/index.php
- https://www.eia.gov/TodayinEnergy/detail.php?id=68344
2. Licensed: licensed product futures and executable spreads. Obtain written research and retention rights; no redistribution.
3. Permissioned: permissioned exposure/cost scenarios optional. No actual records or identifiers in public repo. Verify granular availability, historical vintages and licensing before use.

Illustrative, undiscounted 24-month project ROI only: budget $110k (development/data/maintenance), annual net benefit $90k after direct execution friction, launch delay 5 months, driver $180m monitored exposure × 5 bp. ROI=(B*(24-d)/12-C)/C=29.5%; at 50% benefit -35.2%; zero benefit −100%; annual break-even $69.5k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.

Feasibility: Medium difficulty; public physical model feasible. Publication contribution: Capacity denominator effects in commodity supply. Novelty screen: Different from OPEC/crack forecasts: denominator and physical product-yield identification.

---
## 16 — Remittance fee wedge and recipient-currency cash receipts
Category: B — Domestic/global quant; Emerging-market FX, Mexico/Central America; score 85/100.

Problem/decision: The same gross remittance value can yield different recipient purchasing power when corridor fees and FX spreads vary.

Hypothesis/go threshold: 10% lower next-quarter comparable net-receipt forecast MAE; if target unavailable stop, no tradable FX claim. Null: no material improvement over feasible baseline or any hard constraint violation.

Mathematics: NetReceipt_{c,t}=Gross_{c,t}(1−κ_{c,v}) × FX_{c,t}; κ effective cost share from known corridor survey vintage, 0≤κ≤1; distinguish sender-paid from deducted fees, report scenario bounds. Forecast official comparable receipts only if definitions align.

Baseline: Gross flows, seasonality and FX. Candidate: Corridor-weighted cost scenario regression. Advanced: Hierarchical fee-incidence bounds and selection sensitivity.

Input contract: corridor, survey_quote_date, release_ts, cost_component, flow, fx, fee_incidence. Timing: At actual quarterly survey publication; no latest fee backfill; flow release lag. Leakage/survivorship risks: Survey quote not transaction; official flows may already net costs; route selection.

1. Public first: World Bank Remittance Prices Worldwide public catalog; licenses and restrictions differ. Verified source pages (not datasets downloaded):
- https://datacatalog.worldbank.org/search/dataset/0037898/remittance-prices-worldwide
2. Licensed: licensed FX and corridor transaction aggregates. Obtain written research and retention rights; no redistribution.
3. Permissioned: permissioned fee incidence and actual receipts if obtainable. No actual records or identifiers in public repo. Verify granular availability, historical vintages and licensing before use.

Illustrative, undiscounted 24-month project ROI only: budget $130k (development/data/maintenance), annual net benefit $65k after direct execution friction, launch delay 7 months, driver $130m monitored exposure × 5 bp hypothetical decision value. ROI=(B*(24-d)/12-C)/C=-29.2%; at 50% benefit -64.6%; zero benefit −100%; annual break-even $91.8k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.

Feasibility: High difficulty; target data blocked. Publication contribution: Measurement bounds for cross-border transfer frictions. Novelty screen: Different from Philippines origin mix: recipient cash cost and fee incidence.

---
## 17 — TRACE capped trade-size liquidity inference
Category: B — Domestic/global quant; US corporate bond execution; score 90/100.

Problem/decision: Disseminated capped volumes distort estimates of block liquidity and impact; capped trades are lower bounds rather than exact size.

Hypothesis/go threshold: 10% lower size distribution CRPS on licensed uncapped holdout; 5% lower cost in defensible replay at fill noninferiority 2 pp. Null: no material improvement over feasible baseline or any hard constraint violation.

Mathematics: Likelihood L=Π_uncapped f(q_i|X_i) Π_capped Pr(Q_i≥c_i|X_i); q par, c applicable cap, X issue/market features. Impact policy chooses size x≤approved participation and risk limits; no depth inferred solely from prints.

Baseline: Treat displayed size as exact. Candidate: Right-censored size distribution plus impact regression. Advanced: Joint censored size-impact model with missing-trade sensitivity.

Input contract: bond_id, execution_ts, dissemination_ts, cap_rule, displayed_par, corrected_flag, licensed_uncapped_par. Timing: Before order placement; only disseminated prints and contemporaneous cap rule; delayed full-size data labels. Leakage/survivorship risks: Using later uncapped volume as feature; cancellations; changed thresholds; print ≠ order depth.

1. Public first: FINRA public TRACE description, not free full-size historical data. Verified source pages (not datasets downloaded):
- https://syndication.finra.org/content/what-trace-and-how-can-it-help-me
2. Licensed: licensed uncapped historical TRACE and executable quotes. Obtain written research and retention rights; no redistribution.
3. Permissioned: permissioned execution parent orders and fills. No actual records or identifiers in public repo. Verify granular availability, historical vintages and licensing before use.

Illustrative, undiscounted 24-month project ROI only: budget $155k (development/data/maintenance), annual net benefit $100k after direct execution friction, launch delay 7 months, driver $500m annual eligible turnover × 2 bp. ROI=(B*(24-d)/12-C)/C=-8.6%; at 50% benefit -54.3%; zero benefit −100%; annual break-even $109.4k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.

Feasibility: High difficulty; historical full-size access blocked. Publication contribution: Censored observations and fixed-income liquidity estimation. Novelty screen: Prior TRACE ETF NAV dislocation differs: censor-aware block sizing.

---
## 18 — FDI reinvested earnings versus cash-transfer proxy
Category: B — Domestic/global quant; Global EM FX and sovereign credit; score 89/100.

Problem/decision: Headline direct-investment flows include reinvested earnings that are not equivalent to cross-border cash transfers.

Hypothesis/go threshold: 10% lower next-quarter tail pinball loss across country holdouts; exact component reconciliation. Null: no material improvement over feasible baseline or any hard constraint violation.

Mathematics: F^{adj}=F^{DI}−RE^{DI} on identical sign, direction, period and scope; RE reinvestment component. Adjusted series still includes noncash items, not actual settlement. Fit Qτ(FX stress)=α+β Fadj/reserves+γX.

Baseline: Headline FDI and lagged FX risk. Candidate: Vintage component bridge and quantile panel. Advanced: Hierarchical latent cash-flow bounds with missing components.

Input contract: country, BOP_component, directional_basis, sign, observed_period, release_ts, reserves, FX. Timing: After national or IMF publication, whichever source actually used; record revision vintages. Leakage/survivorship risks: Mixing asset/liability and directional basis; revisions; survivor countries; cash-flow overclaim.

1. Public first: IMF BOP dataset contains financial and primary-income accounts; component coverage must be checked. Verified source pages (not datasets downloaded):
- https://data.imf.org/Datasets/BOP
2. Licensed: licensed FX and sovereign spread history. Obtain written research and retention rights; no redistribution.
3. Permissioned: permissioned analyst country exposure mapping optional. No actual records or identifiers in public repo. Verify granular availability, historical vintages and licensing before use.

Illustrative, undiscounted 24-month project ROI only: budget $120k (development/data/maintenance), annual net benefit $80k after direct execution friction, launch delay 6 months, driver $160m monitored exposure × 5 bp. ROI=(B*(24-d)/12-C)/C=0.0%; at 50% benefit -50.0%; zero benefit −100%; annual break-even $80.0k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.

Feasibility: Medium-high difficulty; public structural monitor possible. Publication contribution: International accounts measurement and monetary pressure. Novelty screen: Different from bilateral portfolio valuation residual: imputed direct-investment reinvestment.

---
## 19 — Australia gas nomination-to-flow imbalance
Category: B — Domestic/global quant; Australian energy markets; score 87/100.

Problem/decision: Pipeline nominations are schedules, not realized gas flows; forecast revisions and deviations can improve balancing risk estimates.

Hypothesis/go threshold: 10% lower next-day pinball loss; 5% lower modeled imbalance cost with zero capacity violations. Null: no material improvement over feasible baseline or any hard constraint violation.

Mathematics: e_{n,t}=F_{n,t}−N_{n,t|t0}; F realized flow, N frozen nomination, t0 pre-delivery cutoff; optimize buffer b≥0 min cb+E[p(e−b)^+]; facility capacity and direction limits.

Baseline: Historical seasonal absolute deviation. Candidate: Vintage-aligned quantile imbalance model. Advanced: Hierarchical network error model with correlated outages.

Input contract: facility_id, gas_day, nomination_vintage, published_at, actual_flow, direction, capacity. Timing: At nomination cutoff; actual flow and later revised nomination excluded; DST gas-day mapping. Leakage/survivorship risks: Historical overwrites, changing nominations, outage notices after decision.

1. Public first: AEMO GBB publishes nominations, flows and capacity outlooks; archive of first vintages unconfirmed. Verified source pages (not datasets downloaded):
- https://www.aemo.com.au/energy-systems/gas/gas-bulletin-board-gbb/data-gbb
2. Licensed: licensed gas balancing prices and hub quotes. Obtain written research and retention rights; no redistribution.
3. Permissioned: permissioned nomination version history if public archive absent. No actual records or identifiers in public repo. Verify granular availability, historical vintages and licensing before use.

Illustrative, undiscounted 24-month project ROI only: budget $135k (development/data/maintenance), annual net benefit $80k after direct execution friction, launch delay 7 months, driver $400m annual eligible balancing exposure × 2 bp. ROI=(B*(24-d)/12-C)/C=-16.0%; at 50% benefit -58.0%; zero benefit −100%; annual break-even $95.3k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.

Feasibility: High difficulty; first-vintage archive blocked. Publication contribution: Forecast vintage errors and physical balancing costs. Novelty screen: Not US takeaway network: planned-versus-realized nomination error and balancing buffer.

---
## 20 — Brazil earmarked credit and bank monetary pass-through
Category: B — Domestic/global quant; Brazil bank equities and rates; score 91/100.

Problem/decision: Regulated or earmarked loans may reprice differently from market-priced credit; aggregate loan rate obscures margin sensitivity.

Hypothesis/go threshold: 10% lower next-quarter bank NII MAE; stable out-of-bank and policy-regime holdouts. Null: no material improvement over feasible baseline or any hard constraint violation.

Mathematics: ΔNII_i≈Σ_k A_ik β_k ΔSelic Δ−Σ_l L_il γ_l ΔSelic Δ; A/L comparable asset/liability balances, β/γ pass-through estimated only on past releases, Δ horizon year fraction; isolate origination mix from outstanding book repricing.

Baseline: Single bank-wide policy-rate beta. Candidate: Segmented distributed lag with fixed exposure weights. Advanced: Hierarchical state-space repricing and policy endogeneity controls.

Input contract: bank_id, credit_type, outstanding_balance, origination_rate, liability_mix, release_ts, NII. Timing: At actual BCB data and issuer disclosure release; never use future Selic decisions. Leakage/survivorship risks: Origination rate not portfolio yield; composition effects; missing exited banks.

1. Public first: BCB earmarked new-credit rate series is value-weighted; bank book breakdown separately needed. Verified source pages (not datasets downloaded):
- https://opendata.bcb.gov.br/pt_BR/dataset/20756-average-interest-rate-of-earmarked-new-credit-operations---total
2. Licensed: licensed bank fundamentals, prices and curves. Obtain written research and retention rights; no redistribution.
3. Permissioned: permissioned analyst mapping of credit type and liabilities. No actual records or identifiers in public repo. Verify granular availability, historical vintages and licensing before use.

Illustrative, undiscounted 24-month project ROI only: budget $125k (development/data/maintenance), annual net benefit $100k after direct execution friction, launch delay 6 months, driver $200m monitored bank exposure × 5 bp. ROI=(B*(24-d)/12-C)/C=20.0%; at 50% benefit -40.0%; zero benefit −100%; annual break-even $83.3k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.

Feasibility: Medium-high difficulty; monitor conditional on exposure data. Publication contribution: Directed credit and heterogeneous monetary transmission. Novelty screen: Different from Pix fee substitution and general deposit beta: directed-credit asset repricing.


## Common evaluation
Preregister primary metric and threshold, chronological train/validation/untouched test, embargo at least the label horizon, clustered/time-block uncertainty intervals, Holm adjustment within comparable test families. Go only when point improvement meets threshold and 95% paired uncertainty interval excludes no improvement (where estimable), all hard invariants pass, and cost-adjusted value survives 2× friction. Underpowered => inconclusive, not pass. Shadow-only ≥60 eligible decisions or ≥2 full reporting cycles as applicable, plus independent human approval; no orders.
