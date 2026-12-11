# Full report — 20 research designs, December 11, 2026

**Research-only:** all hypotheses, thresholds and budgets are proposals. No observed investment returns or operational savings. Portfolio decisions are simulation/monitoring only until approved.

## 01 — Settlement-Aware SFT Principal Accrual Reconstruction
**Category:** A — Securities finance · **Market:** US/EU repo and equity lending · **Priority:** 97/100 (editorial) · **Status:** proposal, implementation BLOCKED.

**Problem:** Accrued balances may follow booked quantities rather than contract-defined settled principal during partial starts and returns.

**Hypothesis and decision:** Replaying settled principal under approved accrual terms reduces adjudicated dollar errors by 25% versus booked-notional billing, with no missed seeded exceptions.

**Mathematics:** A=Σ_d P_d r_d Δ_d; P_d is contract-eligible principal in dollars, r_d annual rate, Δ_d day-count fraction; P_d≥0 and no duplicate cash movements.

**Data contract:** trade ID × settlement leg × day: signed cash, quantities, contractual accrual start/end basis, correction versions, rate and invoice.

**Availability and decision time:** At daily close use confirmed events and approved terms recorded before close; later correction produces a new version.

**Baseline:** Booked notional times daily rate. **Candidate:** Event-sourced decimal accrual ledger. **Advanced:** SMT-checked conservation and independent reference calculator.

**Evaluation and falsification:** Dollar MAE and exception precision; ≥25% lower adjudicated absolute error and 100% seeded principal errors detected.

**Risk and negative fixtures:** Partial start, reversed payment, failed end leg, contractual trade-date exception; do not assume settled basis always applies.

**Capacity, economic value and illustrative ROI:** Illustrative only: total 24-month project cost $110k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $150k after 4 months. Lever: 1,000 adjudicated exceptions/year × $150 average avoidable loss net of review = $150k/year; no double-count with rate amendment auditor. Base ROI 127.3%, 50% benefit ROI 13.6%, zero benefit −100%; break-even annual benefit $66.0k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.

**Difficulty / production feasibility:** Medium; high synthetic feasibility. **Publication potential:** test Replaying settled principal under approved accrual terms reduces adjudicated dollar errors by 25% versus booked-notional billing, with no missed seeded exceptions. using reproducible synthetic or licensed evidence, report null outcomes; novelty not established by literature review.

**Public first:**
- [OFR non-centrally cleared bilateral repo collection](https://www.financialresearch.gov/data/collections/non-centrally-cleared-bilateral-repo-data/) — Reporting documentation and context; transaction-level regulatory collection is not an open microdataset.
- [NY Fed SOFR data](https://www.newyorkfed.org/markets/reference-rates/sofr) — Published aggregate benchmark; not executable individual repo quotes.

**Licensed:** Approved historical reference-rate data where required. **Permissioned private:** Sanitized settlement and invoice histories; contract accrual basis. Do not commit datasets or private records.

**Proposed reusable stack:** decimal,polars,duckdb,hypothesis,z3. **Novelty versus archive:** Different from rate amendments and coupon netting: principal state and contractual accrual start/end only.

[Detailed specification](01-sft-principal-accrual/SPEC.md) · [Evaluation](01-sft-principal-accrual/EVALS.md)

## 02 — Securities-Lending Fee Currency Translation Attribution
**Category:** A — Securities finance · **Market:** USD/EUR/GBP/JPY global stock loan · **Priority:** 96/100 (editorial) · **Status:** proposal, implementation BLOCKED.

**Problem:** Reporting-currency revenue changes blend local fee economics, price movements and currency conversion.

**Hypothesis and decision:** Exact translation attribution reduces unexplained P&L residual by 90% and flags FX-vintage errors before desk performance attribution.

**Mathematics:** Δ(FX×L)=FX_0ΔL+L_0ΔFX+ΔFXΔL; L local fee accrual, FX reporting currency per local unit; contributions sum exactly to total.

**Data contract:** loan × currency × day: local accrual, reporting FX source, conversion policy, booking and corrections.

**Availability and decision time:** At daily reporting cut use only rates actually published/approved; later FX fixes create new snapshots.

**Baseline:** Compare USD revenue day-over-day. **Candidate:** Decimal exact decomposition with separately reported interaction. **Advanced:** Symmetric Shapley decomposition of quantity, fee, price and FX with versioned rate lineage.

**Evaluation and falsification:** Residual dollars and exception precision; ≥90% residual reduction, exact synthetic identity to cent.

**Risk and negative fixtures:** Inverse currency quote, mismatched timezone, rounded values, holiday carry; ECB reference is not a fill.

**Capacity, economic value and illustrative ROI:** Illustrative only: total 24-month project cost $90k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $120k after 3 months. Lever: 1,200 annual investigations × $100 net avoidable effort = $120k/year. Base ROI 133.3%, 50% benefit ROI 16.7%, zero benefit −100%; break-even annual benefit $51.4k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.

**Difficulty / production feasibility:** Low-medium; high synthetic feasibility. **Publication potential:** test Exact translation attribution reduces unexplained P&L residual by 90% and flags FX-vintage errors before desk performance attribution. using reproducible synthetic or licensed evidence, report null outcomes; novelty not established by literature review.

**Public first:**
- [ECB exchange reference rates](https://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/index.es.html) — Indicative reference rates normally updated around 16:00 CET, not transaction prices.

**Licensed:** Licensed executable conversion rates if evaluating actual FX execution. **Permissioned private:** Loan-level currency accruals and approved accounting FX policy. Do not commit datasets or private records.

**Proposed reusable stack:** decimal,polars,duckdb,hypothesis. **Novelty versus archive:** Different from collateral FX hedging and lending yield attribution: reporting currency translation conservation.

[Detailed specification](02-lending-fee-fx-attribution/SPEC.md) · [Evaluation](02-lending-fee-fx-attribution/EVALS.md)

## 03 — Repo Haircut–Rate Joint Quote Frontier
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

[Detailed specification](03-repo-haircut-rate-frontier/SPEC.md) · [Evaluation](03-repo-haircut-rate-frontier/EVALS.md)

## 04 — Primary-Dealer Receive/Deliver Fail Imbalance Monitor
**Category:** A — Securities finance · **Market:** US Treasury and agency funding · **Priority:** 94/100 (editorial) · **Status:** proposal, implementation BLOCKED.

**Problem:** Gross fails alone obscure whether reported receiving and delivering failures are asymmetric across security groups.

**Hypothesis and decision:** Lagged signed asymmetry improves next-report-week gross-fail tail warning pinball loss 10% over gross fails alone.

**Mathematics:** S_t=(R_t−D_t)/(R_t+D_t+ε); R,D weekly reported dollar fails; ε>0; Q_.9(log(1+R_next+D_next)) estimated with lagged S and volume.

**Data contract:** week × asset category: cumulative receive/deliver fails, financing volume, release date and revisions.

**Availability and decision time:** First public release after reporting week; forecast next not-yet-published week.

**Baseline:** Trailing gross fails quantile. **Candidate:** Quantile regression with lagged normalized imbalance. **Advanced:** Multivariate state-space regime model with reporting-break indicators.

**Evaluation and falsification:** Pinball loss, alert precision; ≥10% improvement at same false alert rate.

**Risk and negative fixtures:** Fails include outright trades; no inferred dealer identity or causal direction; test category breaks and zero totals.

**Capacity, economic value and illustrative ROI:** Illustrative only: total 24-month project cost $100k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $90k after 4 months. Lever: 400 analyst hours/year × $150 plus $30k assumed net incident prevention = $90k/year. Base ROI 50.0%, 50% benefit ROI -25.0%, zero benefit −100%; break-even annual benefit $60.0k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.

**Difficulty / production feasibility:** Medium; high for public monitoring, not trade signals. **Publication potential:** test Lagged signed asymmetry improves next-report-week gross-fail tail warning pinball loss 10% over gross fails alone. using reproducible synthetic or licensed evidence, report null outcomes; novelty not established by literature review.

**Public first:**
- [NY Fed primary dealer statistics](https://www.newyorkfed.org/markets/counterparties/primary-dealers-statistics) — Weekly cumulative fails to receive and deliver; outright and financing trades are both included.
- [NY Fed SOFR data](https://www.newyorkfed.org/markets/reference-rates/sofr) — Published aggregate benchmark; not executable individual repo quotes.

**Licensed:** Issue-level repo/fail history for secondary validation. **Permissioned private:** Optional approved aggregate exception history for utility attribution. Do not commit datasets or private records.

**Proposed reusable stack:** statsmodels,polars,scipy,duckdb. **Novelty versus archive:** Unlike individual settlement failure cascades or fail-charge chain, aggregate directional surveillance only.

[Detailed specification](04-dealer-fail-imbalance/SPEC.md) · [Evaluation](04-dealer-fail-imbalance/EVALS.md)

## 05 — Rule 201 Trigger and Stock-Loan Demand Elasticity
**Category:** A — Securities finance · **Market:** US listed equities · **Priority:** 93/100 (editorial) · **Status:** proposal, implementation BLOCKED.

**Problem:** Price-test activation can change immediate short-selling demand; borrow requests may shift differently than trading volume.

**Hypothesis and decision:** Near-threshold matched trigger events improve next-day locate-arrival forecasts 10% over returns and volume alone; causal label only if diagnostics pass.

**Mathematics:** Y_i=α+τT_i+f(x_i)+γZ_i+ε_i; x intraday minimum return relative to −10%, T official trigger status, Y next-session eligible locate count; restrict symmetric bandwidth and pre-event Z.

**Data contract:** security × timestamp: official restriction activation, quote/trade history, locates, security master incl delistings.

**Availability and decision time:** At verified trigger timestamp or next open; never use final intraday low to decide earlier.

**Baseline:** Return/volume Poisson count model. **Candidate:** Threshold-local event panel with matching. **Advanced:** Local randomization RD sensitivity, competing risk and heterogeneous demand.

**Evaluation and falsification:** Count deviance, fill noninferiority; ≥10% lower deviance, density/balance and placebo checks; otherwise predictive only.

**Risk and negative fixtures:** Price crossing endogenous; repeated triggers, halts, exceptions and close-to-close misclassification.

**Capacity, economic value and illustrative ROI:** Illustrative only: total 24-month project cost $150k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $100k after 7 months. Lever: $500m eligible avg inventory × 2bp annual incremental net fee = $100k/year, only if live shadow confirms. Base ROI -5.6%, 50% benefit ROI -52.8%, zero benefit −100%; break-even annual benefit $105.9k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.

**Difficulty / production feasibility:** High; conditional on access and identification. **Publication potential:** test Near-threshold matched trigger events improve next-day locate-arrival forecasts 10% over returns and volume alone using reproducible synthetic or licensed evidence, report null outcomes; novelty not established by literature review.

**Public first:**
- [SEC Rule 201 staff FAQ](https://www.sec.gov/rules-regulations/staff-guidance/trading-markets-frequently-asked-questions-7) — Price test applies after a 10% decline for remainder of that day and following day, subject to exceptions.

**Licensed:** Historical consolidated prices and official restriction event feed. **Permissioned private:** Approved timestamped locate arrivals and fill logs. Do not commit datasets or private records.

**Proposed reusable stack:** statsmodels,linearmodels,scipy,polars. **Novelty versus archive:** Distinct from Reg SHO locate evidence audit and borrow-scarcity depth causality; price-test event to loan demand.

[Detailed specification](05-rule201-borrow-elasticity/SPEC.md) · [Evaluation](05-rule201-borrow-elasticity/EVALS.md)

## 06 — Lendable Tax-Lot Sale Conflict Allocator
**Category:** A — Securities finance · **Market:** US taxable institutional portfolios · **Priority:** 92/100 (editorial) · **Status:** proposal, implementation BLOCKED.

**Problem:** Selling an on-loan tax lot may impose recall or replacement friction absent from tax-lot selection.

**Hypothesis and decision:** Joint lot selection reduces modeled tax-plus-delivery cost by 5% versus highest-basis selection while preserving mandate and settlement obligations.

**Mathematics:** min_x Σ_l x_l[τ_l(P−b_l)+c_l]; x_l shares sold, b_l basis, P price, τ approved marginal tax factor, c expected delivery/recall cost per share; Σx=Q, 0≤x≤eligible lot shares.

**Data contract:** account × lot × security: cost basis, holding period, on-loan quantity, availability, sale instruction, approved tax policy.

**Availability and decision time:** At approved sale instruction; use only predecision lot and loan states; no future gains or final recall confirmation.

**Baseline:** Highest eligible basis lot first. **Candidate:** Mixed-integer cost-aware lot selector. **Advanced:** Scenario stochastic recourse for return timing, tax consequences and replacement.

**Evaluation and falsification:** Net modeled cost, settlement misses, tax-rule violations; ≥5% reduction and zero seeded eligibility breaches.

**Risk and negative fixtures:** Wash-sale interaction, unobserved other accounts, fungible securities versus bookkeeping lot assignment; no automatic tax certification.

**Capacity, economic value and illustrative ROI:** Illustrative only: total 24-month project cost $135k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $110k after 6 months. Lever: 2,000 eligible sales × $55 net avoided costs = $110k/year. Base ROI 22.2%, 50% benefit ROI -38.9%, zero benefit −100%; break-even annual benefit $90.0k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.

**Difficulty / production feasibility:** High; conditional on tax and custody approval. **Publication potential:** test Joint lot selection reduces modeled tax-plus-delivery cost by 5% versus highest-basis selection while preserving mandate and settlement obligations. using reproducible synthetic or licensed evidence, report null outcomes; novelty not established by literature review.

**Public first:**
- [IRS Publication 550](https://www.irs.gov/publications/p550) — US investment tax background including wash sales; not legal or tax advice or a determination for any account.

**Licensed:** Historical market prices and corporate-action adjusted basis feeds. **Permissioned private:** Approved lots, actual instructions and tax counsel rules. Do not commit datasets or private records.

**Proposed reusable stack:** ortools,highspy,polars,decimal. **Novelty versus archive:** Unlike recall stopping, sale is exogenous and choice is tax lot/delivery path.

[Detailed specification](06-loan-taxlot-sale-conflict/SPEC.md) · [Evaluation](06-loan-taxlot-sale-conflict/EVALS.md)

## 07 — Stock Split Loan Entitlement Quantity Reconciliation
**Category:** A — Securities finance · **Market:** US equity lending · **Priority:** 91/100 (editorial) · **Status:** proposal, implementation BLOCKED.

**Problem:** Split ratios and fractional settlement can produce inconsistent post-event loan quantities and claims.

**Hypothesis and decision:** Rational-arithmetic event replay catches all seeded quantity mismatches and reduces false exceptions 25% against rounded balance checks.

**Mathematics:** q*=q_old a/b; q_int=approved_round(q*); f=q*−q_int; q_int+f=q*, with cash-in-lieu valued only if separately authorized.

**Data contract:** loan × event × allocation: official ratio numerator/denominator, effective date, receipt, entitlement, fractional disposition, corrections.

**Availability and decision time:** At event notice for provisional check; final reconciliation only when confirmed allocation available.

**Baseline:** Rounded post-split quantity check. **Candidate:** Rational-number entitlement ledger. **Advanced:** Property-based multi-event graph with reverse-split and symbol transition replay.

**Evaluation and falsification:** 100% seeded mismatches, ≥25% fewer false escalations, zero duplicate claims.

**Risk and negative fixtures:** Reverse split, fractional rules differ, late correction, special distributions; do not assume universal rounding.

**Capacity, economic value and illustrative ROI:** Illustrative only: total 24-month project cost $95k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $110k after 4 months. Lever: 1,000 exceptions/year × $110 net effort/error avoidance = $110k. Base ROI 93.0%, 50% benefit ROI -3.5%, zero benefit −100%; break-even annual benefit $57.0k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.

**Difficulty / production feasibility:** Medium; high synthetic feasibility. **Publication potential:** test Rational-arithmetic event replay catches all seeded quantity mismatches and reduces false exceptions 25% against rounded balance checks. using reproducible synthetic or licensed evidence, report null outcomes; novelty not established by literature review.

**Public first:**
- [DTCC distributions service](https://www.dtcc.com/products-and-services/asset-services/corporate-actions-processing/distributions) — Service includes stock splits and other distribution events; participant entitlements are access controlled.
- [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Public submissions and XBRL financial facts; full text and issuer disclosure timestamps need separate parsing.

**Licensed:** Corporate action data feeds and security master history. **Permissioned private:** Authorized loan quantity/entitlement records and agreements. Do not commit datasets or private records.

**Proposed reusable stack:** fractions,decimal,polars,hypothesis. **Novelty versus archive:** Prior manufactured-dividend research focused payment economics; this focuses physical share/claim conservation.

[Detailed specification](07-loan-split-entitlement/SPEC.md) · [Evaluation](07-loan-split-entitlement/EVALS.md)

## 08 — CCP Cash-Margin Remuneration Opportunity Cost
**Category:** A — Securities finance · **Market:** US cleared repo · **Priority:** 90/100 (editorial) · **Status:** proposal, implementation BLOCKED.

**Problem:** Cash posted as margin may earn different interest than its marginal funding cost; ignoring remuneration distorts cash-versus-security choices.

**Hypothesis and decision:** Accrual-aware choice lowers approved collateral carry 5% relative to fixed cash preference at identical margin coverage.

**Mathematics:** min_x x(r_f−r_c)Δ + Σ_i y_i c_i Δ + transfer_cost; x cash dollars, r_f funding rate, r_c credited margin rate, y_i eligible securities market value, c_i opportunity rate; x+Σ_i(1−h_i)y_i≥M.

**Data contract:** member × margin account × day: balances, credited rates, value dates, eligible securities, haircuts, treasury rates.

**Availability and decision time:** Before authorized daily collateral decision; only published terms and available balances; reconcile realized credits later.

**Baseline:** Fixed cash fraction. **Candidate:** Linear collateral carry optimization. **Advanced:** Scenario recourse for uncertain crediting schedules and liquidity minima.

**Evaluation and falsification:** Net carry, credit residual and coverage; ≥5% lower cost, zero coverage breaches.

**Risk and negative fixtures:** Interest treatment varies by account/CCP; do not assume SOFR remuneration or access to all collateral.

**Capacity, economic value and illustrative ROI:** Illustrative only: total 24-month project cost $140k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $100k after 6 months. Lever: $400m average eligible balance × 2.5bp net savings = $100k/year. Base ROI 7.1%, 50% benefit ROI -46.4%, zero benefit −100%; break-even annual benefit $93.3k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.

**Difficulty / production feasibility:** Medium; conditional on account terms. **Publication potential:** test Accrual-aware choice lowers approved collateral carry 5% relative to fixed cash preference at identical margin coverage. using reproducible synthetic or licensed evidence, report null outcomes; novelty not established by literature review.

**Public first:**
- [NY Fed SOFR data](https://www.newyorkfed.org/markets/reference-rates/sofr) — Published aggregate benchmark; not executable individual repo quotes.
- [NY Fed reference rate methodology](https://www.newyorkfed.org/markets/reference-rates/additional-information-about-reference-rates) — SOFR uses volume-weighted median and publishes selected percentiles.

**Licensed:** Approved eligible security pricing. **Permissioned private:** Current clearing agreement, actual credited interest and collateral balances. Do not commit datasets or private records.

**Proposed reusable stack:** cvxpy,polars,decimal. **Novelty versus archive:** Different from IM attribution, cross-margin offsets and loan rebate floors: remuneration on posted CCP cash.

[Detailed specification](08-ccp-cash-remuneration/SPEC.md) · [Evaluation](08-ccp-cash-remuneration/EVALS.md)

## 09 — Loan Minimum-Fee and Invoice Aggregation Assurance
**Category:** A — Securities finance · **Market:** Global agent securities lending · **Priority:** 89/100 (editorial) · **Status:** proposal, implementation BLOCKED.

**Problem:** Per-line versus per-invoice minima and currency rounding can cause systematic billing errors even with correct rates and quantities.

**Hypothesis and decision:** Contract-scope-aware aggregation catches all seeded minimum-fee misapplications and cuts verified invoice adjustment dollars 20%.

**Mathematics:** I_g=max(m_g,Σ_{i∈g} a_i) if approved group rule; m minimum dollars, a unrounded accrual; otherwise approved per-line rule; apply currency rounding once at defined boundary.

**Data contract:** invoice group × contract × loan line: accruals, currency, group key, minimum fee, rounding convention, amendments.

**Availability and decision time:** At invoice generation using effective approved schedule known by cutoff.

**Baseline:** Round each line and sum. **Candidate:** Decimal contractual grouping evaluator. **Advanced:** Symbolic equivalence tests across tiers, minima and credit notes.

**Evaluation and falsification:** Adjustment dollar MAE, exact cent matches; ≥20% fewer verified errors and all seeded boundary cases caught.

**Risk and negative fixtures:** Minimum may not apply to credits, netting or all counterparties; missing schedule means abstain.

**Capacity, economic value and illustrative ROI:** Illustrative only: total 24-month project cost $85k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $90k after 3 months. Lever: 1,500 invoice exceptions × $60 avoidable net cost = $90k/year. Base ROI 85.3%, 50% benefit ROI -7.4%, zero benefit −100%; break-even annual benefit $48.6k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.

**Difficulty / production feasibility:** Low-medium; high synthetic feasibility. **Publication potential:** test Contract-scope-aware aggregation catches all seeded minimum-fee misapplications and cuts verified invoice adjustment dollars 20%. using reproducible synthetic or licensed evidence, report null outcomes; novelty not established by literature review.

**Public first:**
- [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Public submissions and XBRL financial facts; full text and issuer disclosure timestamps need separate parsing.

**Licensed:** No market data required for synthetic engine; reference FX if needed. **Permissioned private:** Approved fee schedule, invoice grouping and adjudications. Do not commit datasets or private records.

**Proposed reusable stack:** decimal,duckdb,hypothesis,z3. **Novelty versus archive:** Distinct from rate amendment and loan dust-lot consolidation: fixed invoice fee scope and rounding, no trade modification.

[Detailed specification](09-loan-minimum-fee-invoice/SPEC.md) · [Evaluation](09-loan-minimum-fee-invoice/EVALS.md)

## 10 — SOFR Volume-Median Influence and Clearing-Mix Sensitivity
**Category:** A — Securities finance · **Market:** US Treasury repo benchmark risk · **Priority:** 88/100 (editorial) · **Status:** proposal, implementation BLOCKED.

**Problem:** A stable median can conceal sensitivity to marginal changes in volume distribution around its central rank.

**Hypothesis and decision:** Public percentile-based sensitivity bands improve next-release SOFR move calibration versus rate persistence; microdata counterfactuals explicitly conditional.

**Mathematics:** m=inf{r:F_w(r)≥0.5}; F_w(r)=Σ_j v_j1(r_j≤r)/Σv_j; perturbed F=(1−a)F+aG for added-volume share a∈[0,1], scenario CDF G.

**Data contract:** business day × rate percentile: published SOFR quantiles/volume; optional eligible transaction rates/weights.

**Availability and decision time:** After actual benchmark release; freeze vintage and model next release; no intraday assumption.

**Baseline:** Persistence and trailing median move. **Candidate:** Partial-identification bounds using published quantiles. **Advanced:** Weighted empirical CDF perturbation on authorized eligible trades.

**Evaluation and falsification:** Interval coverage at least 90% for nominal 90% bands and ≥10% lower interval score vs baseline; no claim of exact influence with aggregates.

**Risk and negative fixtures:** Quantile interpolation not identified; compositional filtering, unknown G, benchmark revisions; compare wide honest bounds.

**Capacity, economic value and illustrative ROI:** Illustrative only: total 24-month project cost $115k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $90k after 5 months. Lever: 500 analyst hours × $140 net plus $20k assumed monitoring utility = $90k/year. Base ROI 23.9%, 50% benefit ROI -38.0%, zero benefit −100%; break-even annual benefit $72.6k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.

**Difficulty / production feasibility:** Medium-high; high public bounds prototype, microdata blocked. **Publication potential:** test Public percentile-based sensitivity bands improve next-release SOFR move calibration versus rate persistence using reproducible synthetic or licensed evidence, report null outcomes; novelty not established by literature review.

**Public first:**
- [NY Fed reference rate methodology](https://www.newyorkfed.org/markets/reference-rates/additional-information-about-reference-rates) — SOFR uses volume-weighted median and publishes selected percentiles.
- [NY Fed SOFR data](https://www.newyorkfed.org/markets/reference-rates/sofr) — Published aggregate benchmark; not executable individual repo quotes.
- [OFR analysis of potential clearing effect on SOFR, October 20 2026](https://www.financialresearch.gov/the-ofr-blog/2026/10/20/how-treasury-clearing-rule-repo-affect-sofr/) — Research scenario about changes to benchmark inputs, not a forecast of actual clearing volumes.

**Licensed:** Eligible transaction-level market data if accessible under license. **Permissioned private:** Optional approved scenario weights; no regulator microdata assumed. Do not commit datasets or private records.

**Proposed reusable stack:** numpy,scipy,polars,statsmodels. **Novelty versus archive:** Different from benchmark outage monitor and fragmentation nowcast: distributional perturbation of benchmark statistic.

[Detailed specification](10-sofr-median-influence/SPEC.md) · [Evaluation](10-sofr-median-influence/EVALS.md)

## 11 — US Earnings Guidance Interval Calibration
**Category:** B — Domestic/global quant · **Market:** US listed equities · **Priority:** 97/100 (editorial) · **Status:** proposal, implementation BLOCKED.

**Problem:** Management guidance ranges are not necessarily calibrated probabilistic intervals; comparing midpoints loses information.

**Hypothesis and decision:** Issuer/sector-specific calibrated intervals improve next-quarter earnings interval score 10% over unadjusted guidance, at ≥70% coverage of eligible issuers.

**Mathematics:** S_α(l,u;y)=(u−l)+(2/α)(l−y)_++(2/α)(y−u)_+; l,u calibrated bounds, y comparable reported metric, α nominal miscoverage; require l≤u.

**Data contract:** issuer × metric × filing accession: guidance range, basis, fiscal period, release time, subsequent first reported outcome.

**Availability and decision time:** After first verified public guidance; corrections become new events; outcome never input.

**Baseline:** Unadjusted guidance endpoints with stated nominal calibration assumption. **Candidate:** Hierarchical conformal calibration stratified by metric and horizon. **Advanced:** Distributional regression with selective prediction and revision hazard.

**Evaluation and falsification:** Interval score, empirical coverage, extraction precision ≥98%; ≥10% score improvement at ≥70% eligible coverage.

**Risk and negative fixtures:** Non-GAAP definition changes, selective guidance and withdrawn guidance, fiscal periods; include delistings.

**Capacity, economic value and illustrative ROI:** Illustrative only: total 24-month project cost $120k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $140k after 5 months. Lever: 800 research hours × $125 plus $40k assumed avoided forecast errors = $140k/year. Base ROI 84.7%, 50% benefit ROI -7.6%, zero benefit −100%; break-even annual benefit $75.8k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.

**Difficulty / production feasibility:** Medium; high public filing prototype. **Publication potential:** test Issuer/sector-specific calibrated intervals improve next-quarter earnings interval score 10% over unadjusted guidance, at ≥70% coverage of eligible issuers. using reproducible synthetic or licensed evidence, report null outcomes; novelty not established by literature review.

**Public first:**
- [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Public submissions and XBRL financial facts; full text and issuer disclosure timestamps need separate parsing.

**Licensed:** Licensed point-in-time consensus and market data for incremental pricing study. **Permissioned private:** Optional approved research forecast logs. Do not commit datasets or private records.

**Proposed reusable stack:** pydantic,polars,scikit-learn,statsmodels. **Novelty versus archive:** Unlike ATM dilution or segment disclosure, interval calibration and guidance-to-realization metric identity.

[Detailed specification](11-guidance-interval-calibration/SPEC.md) · [Evaluation](11-guidance-interval-calibration/EVALS.md)

## 12 — Taiwan Semiconductor Electricity Tariff Pass-Through
**Category:** B — Domestic/global quant · **Market:** Taiwan semiconductor foundries and supply chain · **Priority:** 96/100 (editorial) · **Status:** proposal, implementation BLOCKED.

**Problem:** Electricity price changes impact fabrication costs heterogeneously depending on power intensity and contractual pass-through.

**Hypothesis and decision:** Predetermined energy-intensity × tariff changes improve next-quarter gross-margin MAE 10% versus FX, utilization and revenue growth alone.

**Mathematics:** ΔGM_i=α_i+β e_i Δp_t+γZ_i+ε; e kWh per revenue dollar, Δp tariff USD/kWh after conversion; implied margin impact dimensionless; use bounds when e missing.

**Data contract:** issuer × quarter × tariff class: public tariff notices, power consumption/disclosures, revenue, capacity utilization, FX.

**Availability and decision time:** After verified tariff announcement and relevant filing publication; treatment dates separate from implementation.

**Baseline:** Lagged margin + utilization + FX panel. **Candidate:** Exposure-weighted panel with tariff effective-date events. **Advanced:** Partial-identification bounds and causal event study with matched non-exposed peers.

**Evaluation and falsification:** Margin MAE, out-of-issuer error; ≥10% improvement and sign stability; no causal claim absent parallel trends.

**Risk and negative fixtures:** Tariff exposure and electricity intensity often undisclosed, contracts and energy hedges differ, customer price resets.

**Capacity, economic value and illustrative ROI:** Illustrative only: total 24-month project cost $145k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $100k after 7 months. Lever: $50m illustrative risk budget × 20bp annual avoided modeling loss = $100k/year; no trading alpha assumed. Base ROI -2.3%, 50% benefit ROI -51.1%, zero benefit −100%; break-even annual benefit $102.4k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.

**Difficulty / production feasibility:** High; medium, official tariff series verification BLOCKED. **Publication potential:** test Predetermined energy-intensity × tariff changes improve next-quarter gross-margin MAE 10% versus FX, utilization and revenue growth alone. using reproducible synthetic or licensed evidence, report null outcomes; novelty not established by literature review.

**Public first:**
- [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Public submissions and XBRL financial facts; full text and issuer disclosure timestamps need separate parsing.
- [ECB exchange reference rates](https://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/index.es.html) — Indicative reference rates normally updated around 16:00 CET, not transaction prices.

**Licensed:** Taiwan point-in-time market prices and historical electricity tariff schedules if licensed. **Permissioned private:** Optional approved exposure mapping; authoritative tariff archives must be verified separately. Do not commit datasets or private records.

**Proposed reusable stack:** polars,statsmodels,linearmodels,cvxpy. **Novelty versus archive:** Different from AI power-capex and Korean chip exports: regulated input cost pass-through to operating margins.

[Detailed specification](12-taiwan-chip-power-tariffs/SPEC.md) · [Evaluation](12-taiwan-chip-power-tariffs/EVALS.md)

## 13 — Philippines Remittance Origin Mix and PHP Risk
**Category:** B — Domestic/global quant · **Market:** Philippines and major remittance-origin economies · **Priority:** 95/100 (editorial) · **Status:** proposal, implementation BLOCKED.

**Problem:** Headline USD remittance growth mixes source-country currency valuation, seasonal transfers and real income.

**Hypothesis and decision:** Origin-weighted, lag-safe remittance innovations improve next-month PHP realized-volatility forecasts 10% over FX and seasonality.

**Mathematics:** z_t=Σ_c w_{c,t−1}[Δlog R_{c,t}−season_c−Δlog FX_c]; R USD remittance, FX_c USD per source currency, w trailing available share; treat as proxy not exact origin conversion.

**Data contract:** country/source × reference month: BSP USD remittances, published time, source exchange rates, local FX.

**Availability and decision time:** At observed public monthly release, forecast following 30 days; not the reference month.

**Baseline:** AR seasonal PHP volatility. **Candidate:** Origin-weighted distributed lag. **Advanced:** Mixed-frequency hierarchical state-space with routing and conversion uncertainty.

**Evaluation and falsification:** Volatility MAE, calibration and FX hedge RMSE; ≥10% error reduction and stable sign on held-out regimes.

**Risk and negative fixtures:** Reported sending countries may be intermediary banks; USD denomination need not equal source currency; apply zero/missing handling.

**Capacity, economic value and illustrative ROI:** Illustrative only: total 24-month project cost $125k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $90k after 6 months. Lever: $50m eligible hedge exposure × 18bp assumed net annual benefit = $90k/year. Base ROI 8.0%, 50% benefit ROI -46.0%, zero benefit −100%; break-even annual benefit $83.3k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.

**Difficulty / production feasibility:** Medium-high; high public monitor, execution conditional. **Publication potential:** test Origin-weighted, lag-safe remittance innovations improve next-month PHP realized-volatility forecasts 10% over FX and seasonality. using reproducible synthetic or licensed evidence, report null outcomes; novelty not established by literature review.

**Public first:**
- [BSP overseas Filipino cash remittances table](https://www.bsp.gov.ph/Statistics/External/ofw2.aspx) — Country/source monthly USD cash remittances; reference period is not release date.
- [ECB exchange reference rates](https://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/index.es.html) — Indicative reference rates normally updated around 16:00 CET, not transaction prices.

**Licensed:** Executable PHP NDF/spot and macro calendars. **Permissioned private:** Approved aggregate hedging exposure only. Do not commit datasets or private records.

**Proposed reusable stack:** statsmodels,pymc,polars. **Novelty versus archive:** Unlike EM IIP fragility and RMB fixing, household transfer composition and realized FX risk.

[Detailed specification](13-philippines-remittance-fx/SPEC.md) · [Evaluation](13-philippines-remittance-fx/EVALS.md)

## 14 — Poland EU Recovery Disbursement to Construction Backlog
**Category:** B — Domestic/global quant · **Market:** Poland, Central European infrastructure equities · **Priority:** 94/100 (editorial) · **Status:** proposal, implementation BLOCKED.

**Problem:** Announced funding is often mistaken for actual disbursement or project revenue.

**Hypothesis and decision:** Payment and milestone states improve two-quarter contractor order-book growth forecast MAE 10% over announced funding totals.

**Mathematics:** B_it=Σ_p e_ip Σ_s a_ps 1(status_s known≤t); e pre-event exposure weight, a EUR authorized/disbursed amount, separate states to avoid double count; estimate growth vs B.

**Data contract:** project/milestone × dated decision × issuer: payment request, authorization, actual disbursement, award, backlog, EUR/PLN.

**Availability and decision time:** At publication of official decision; do not treat approval as cash receipt.

**Baseline:** Announced national program total plus lagged backlog. **Candidate:** Multi-state milestone ledger and distributed lag panel. **Advanced:** Hierarchical project-to-firm exposure intervals and matched event study.

**Evaluation and falsification:** Backlog MAE, evidence-state precision ≥98%; ≥10% MAE improvement across issuer holdouts.

**Risk and negative fixtures:** No reliable allocation to specific company; avoid double counting amendments; staggered macro confounding.

**Capacity, economic value and illustrative ROI:** Illustrative only: total 24-month project cost $115k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $90k after 5 months. Lever: 600 analyst hours × $120 + $18k assumed avoided errors = $90k/year. Base ROI 23.9%, 50% benefit ROI -38.0%, zero benefit −100%; break-even annual benefit $72.6k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.

**Difficulty / production feasibility:** Medium-high; high official event ledger, conditional issuer mapping. **Publication potential:** test Payment and milestone states improve two-quarter contractor order-book growth forecast MAE 10% over announced funding totals. using reproducible synthetic or licensed evidence, report null outcomes; novelty not established by literature review.

**Public first:**
- [European Commission Poland recovery plan and payment decisions](https://reforms-investments.ec.europa.eu/recovery-and-resilience-facility-1/country-pages/polands-recovery-and-resilience-plan_en) — Separately documents payment requests, decisions and plan amendments.
- [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Public submissions and XBRL financial facts; full text and issuer disclosure timestamps need separate parsing.

**Licensed:** Historical Warsaw equity prices and local contractor disclosures where licensed. **Permissioned private:** Approved issuer coverage mapping if applicable. Do not commit datasets or private records.

**Proposed reusable stack:** duckdb,pydantic,polars,statsmodels. **Novelty versus archive:** Different from Mexico nearshoring or trade shocks: funding-to-procurement stage transitions.

[Detailed specification](14-poland-eu-payment-backlog/SPEC.md) · [Evaluation](14-poland-eu-payment-backlog/EVALS.md)

## 15 — Turkey IAS 29 Monetary Gain/Loss Comparability
**Category:** B — Domestic/global quant · **Market:** Turkey and international IFRS equity investors · **Priority:** 93/100 (editorial) · **Status:** proposal, implementation BLOCKED.

**Problem:** Inflation restatement and monetary gains/losses complicate comparing profitability across periods and firms.

**Hypothesis and decision:** Evidence-grounded comparable operating profit improves next-quarter real operating cash flow forecast MAE 10% over nominal reported margin.

**Mathematics:** P_real=Σ_j P_j I_T/I_j for eligible historical amounts; I price index; net monetary gain/loss G retained separately; no double restatement; use issuer reported policy.

**Data contract:** issuer × fiscal period × filing version: inflation indices, restated line items, monetary result, cash flow, functional currency.

**Availability and decision time:** After official filing and index release; prior vintages remain unchanged.

**Baseline:** Reported nominal/raw margin ranking. **Candidate:** Accounting normalization with reconciliation and abstention. **Advanced:** Measurement-error panel with uncertain exposure to monetary assets.

**Evaluation and falsification:** Reconciliation residual and cash-flow MAE; ≥98% extraction precision, ≥10% MAE improvement at ≥60% coverage.

**Risk and negative fixtures:** Applying restatement twice, functional currency mismatch, IFRS changes; missing disclosed index or policy means block.

**Capacity, economic value and illustrative ROI:** Illustrative only: total 24-month project cost $130k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $100k after 6 months. Lever: 700 analyst hours × $120 + $16k research rework = $100k/year. Base ROI 15.4%, 50% benefit ROI -42.3%, zero benefit −100%; break-even annual benefit $86.7k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.

**Difficulty / production feasibility:** High; medium until filing/index history verified. **Publication potential:** test Evidence-grounded comparable operating profit improves next-quarter real operating cash flow forecast MAE 10% over nominal reported margin. using reproducible synthetic or licensed evidence, report null outcomes; novelty not established by literature review.

**Public first:**
- [IFRS IAS 29 overview](https://www.ifrs.org/issued-standards/list-of-standards/ias-29-financial-reporting-in-hyperinflationary-economies/) — Restatement in end-period purchasing-power units and separate monetary gain/loss disclosure.
- [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Public submissions and XBRL financial facts; full text and issuer disclosure timestamps need separate parsing.

**Licensed:** Turkey financial filings, historical price index and security prices where licensed. **Permissioned private:** Optional approved accounting classifications. Do not commit datasets or private records.

**Proposed reusable stack:** decimal,pydantic,duckdb,statsmodels. **Novelty versus archive:** Different from intangible depreciation and XBRL cash-conversion restatements: inflation accounting regime comparability.

[Detailed specification](15-turkey-ias29-comparability/SPEC.md) · [Evaluation](15-turkey-ias29-comparability/EVALS.md)

## 16 — US Corporate Bond Covenant Amendment Risk
**Category:** B — Domestic/global quant · **Market:** US corporate credit · **Priority:** 92/100 (editorial) · **Status:** proposal, implementation BLOCKED.

**Problem:** Bond indenture amendments can change creditor protections without changes in headline leverage ratios.

**Hypothesis and decision:** Evidence-coded amendments improve twelve-month adverse credit-event Brier score 10% over rating/leverage baseline.

**Mathematics:** logit p=α+βΔC+γZ; ΔC vector of approved clause-state changes, Z pre-event credit covariates; no inferred legal effect from extraction alone.

**Data contract:** issuer × issue × indenture version: executed/amended documents, filing timestamps, approved clause taxonomy, credit events.

**Availability and decision time:** At filed amendment timestamp and independently approved mapping; future agreement or outcome excluded.

**Baseline:** Rating/leverage logistic. **Candidate:** Clause-difference extraction + hierarchical hazard. **Advanced:** Competing-risk survival with partial identification of ambiguous clauses.

**Evaluation and falsification:** Brier, calibration, ≥98% clause evidence precision; ≥10% Brier gain and no unsupported clause classification.

**Risk and negative fixtures:** Amendments endogenous to distress; missing exhibits and applicability, legal uncertainty; avoid causal claim.

**Capacity, economic value and illustrative ROI:** Illustrative only: total 24-month project cost $145k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $100k after 7 months. Lever: 500 analyst hours × $150 + $25k assumed review savings = $100k/year. Base ROI -2.3%, 50% benefit ROI -51.1%, zero benefit −100%; break-even annual benefit $102.4k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.

**Difficulty / production feasibility:** High; medium due legal and document coverage. **Publication potential:** test Evidence-coded amendments improve twelve-month adverse credit-event Brier score 10% over rating/leverage baseline. using reproducible synthetic or licensed evidence, report null outcomes; novelty not established by literature review.

**Public first:**
- [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Public submissions and XBRL financial facts; full text and issuer disclosure timestamps need separate parsing.

**Licensed:** Licensed bond pricing, rating history and default datasets. **Permissioned private:** Optional approved legal review labels. Do not commit datasets or private records.

**Proposed reusable stack:** pydantic,polars,lifelines,statsmodels. **Novelty versus archive:** Different from Chapter 11 DIP waterfall: pre-distress contract changes and prospective credit risk.

[Detailed specification](16-bond-covenant-amendment-risk/SPEC.md) · [Evaluation](16-bond-covenant-amendment-risk/EVALS.md)

## 17 — Tax-Aware Multi-Account Equity Rebalancing Under Wash-Sale Constraints
**Category:** B — Domestic/global quant · **Market:** US taxable portfolios with global equity exposures · **Priority:** 91/100 (editorial) · **Status:** proposal, implementation BLOCKED.

**Problem:** Tracking error, transaction cost and cross-account tax-loss restrictions are often optimized independently.

**Hypothesis and decision:** Tax-aware lot optimization reduces discounted after-tax implementation cost 10% versus periodic rebalancing at comparable tracking error.

**Mathematics:** min_x (w(x)−w*)'Σ(w(x)−w*)+λ C(x)+η T(x); x lot trades, Σ covariance, C dollars trading cost, T discounted incremental tax dollars; scale λ,η to risk units, enforce turnover and approved wash-sale policy.

**Data contract:** account × lot × daily trade: basis, holdings, purchases within review window, exposure mapping, tax assumptions.

**Availability and decision time:** Before proposed rebalance using approved current and prior trades; future purchases controlled by explicit policy, not known future prices.

**Baseline:** Periodic rebalance + separate loss harvesting. **Candidate:** Mixed-integer multi-account optimizer. **Advanced:** Multi-period stochastic tax deferral valuation with tracking-risk budget.

**Evaluation and falsification:** After-tax terminal liquidation value, tracking error, violations; ≥10% cost improvement and zero seeded prohibited cases.

**Risk and negative fixtures:** Substantially identical classification legally uncertain; household/account scope incomplete; deferred tax not permanent alpha.

**Capacity, economic value and illustrative ROI:** Illustrative only: total 24-month project cost $165k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $150k after 7 months. Lever: $100m illustrative eligible AUM × 15bp annual net tax/implementation value = $150k/year. Base ROI 28.8%, 50% benefit ROI -35.6%, zero benefit −100%; break-even annual benefit $116.5k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.

**Difficulty / production feasibility:** High; medium, legal and full-account coverage necessary. **Publication potential:** test Tax-aware lot optimization reduces discounted after-tax implementation cost 10% versus periodic rebalancing at comparable tracking error. using reproducible synthetic or licensed evidence, report null outcomes; novelty not established by literature review.

**Public first:**
- [IRS Publication 550](https://www.irs.gov/publications/p550) — US investment tax background including wash sales; not legal or tax advice or a determination for any account.

**Licensed:** Point-in-time total return and transaction-cost data. **Permissioned private:** Approved full account/lots and tax-policy review. Do not commit datasets or private records.

**Proposed reusable stack:** cvxpy,ortools,polars,decimal. **Novelty versus archive:** Prior global pension rebalancing is contribution-based; this optimizes tax-lot deferral across accounts.

[Detailed specification](17-equity-tax-aware-rebalance/SPEC.md) · [Evaluation](17-equity-tax-aware-rebalance/EVALS.md)

## 18 — Official Gold Reserve Quantity versus Valuation Factor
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

[Detailed specification](18-gold-reserve-quantity-factor/SPEC.md) · [Evaluation](18-gold-reserve-quantity-factor/EVALS.md)

## 19 — New Zealand Dairy Auction Product-Mix and NZD Risk
**Category:** B — Domestic/global quant · **Market:** New Zealand dairy exporters, NZD and commodities · **Priority:** 89/100 (editorial) · **Status:** proposal, implementation BLOCKED.

**Problem:** Headline auction index mixes products with different importance for exporter revenue and margins.

**Hypothesis and decision:** Predefined export-basket price surprises improve next-month NZD or exporter revenue-risk forecast MAE 10% versus aggregate auction change.

**Mathematics:** S_t=Σ_p w_{p,t−1}[Δlog P_pt−E_{t−1}Δlog P_pt]; P USD/tonne per product/contract, w pre-event fixed normalized product weight; Σw=1.

**Data contract:** auction event × product × delivery period: product price, supply/volume, timestamp, historical basket, FX.

**Availability and decision time:** At published event results, next executable market session; weights pre-event and never contemporaneous sold mix.

**Baseline:** Headline GDT index change + FX persistence. **Candidate:** Fixed-basket distributed lag. **Advanced:** Hierarchical product/tenor state-space with composition uncertainty.

**Evaluation and falsification:** NZD volatility/revenue forecast MAE, net hedge cost; ≥10% improvement across held-out events.

**Risk and negative fixtures:** Selection of traded products, contract month changes, FX reaction before result access; no fill claim.

**Capacity, economic value and illustrative ROI:** Illustrative only: total 24-month project cost $110k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $80k after 5 months. Lever: $40m illustrative eligible hedge exposure × 20bp annual net benefit = $80k/year. Base ROI 15.2%, 50% benefit ROI -42.4%, zero benefit −100%; break-even annual benefit $69.5k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.

**Difficulty / production feasibility:** Medium; high public prototype, licensed execution conditional. **Publication potential:** test Predefined export-basket price surprises improve next-month NZD or exporter revenue-risk forecast MAE 10% versus aggregate auction change. using reproducible synthetic or licensed evidence, report null outcomes; novelty not established by literature review.

**Public first:**
- [Global Dairy Trade event results](https://www.globaldairytrade.info/en/product-results) — Product-level results and quantities; historical release snapshots must be acquired.
- [ECB exchange reference rates](https://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/index.es.html) — Indicative reference rates normally updated around 16:00 CET, not transaction prices.

**Licensed:** Executable NZD forwards, export company financial data and historical auction archives. **Permissioned private:** Optional approved hedge exposure. Do not commit datasets or private records.

**Proposed reusable stack:** polars,statsmodels,pymc. **Novelty versus archive:** Distinct from Korean semiconductor unit-value/volume and palm/soy substitution: dairy auction contract mix and FX risk.

[Detailed specification](19-nz-dairy-product-mix/SPEC.md) · [Evaluation](19-nz-dairy-product-mix/EVALS.md)

## 20 — EU Rail Entry and Airline Route Yield Substitution
**Category:** B — Domestic/global quant · **Market:** European short-haul passenger transport equities · **Priority:** 88/100 (editorial) · **Status:** proposal, implementation BLOCKED.

**Problem:** Rail competition can reduce airline pricing power on substitutable corridors, beyond fuel or broad travel demand.

**Hypothesis and decision:** First-service-date rail entry improves route-level airline yield forecasts by 10% over seasonal demand and fuel baselines.

**Mathematics:** Y_rt=α_r+δ_t+Σ_k β_k 1(t−T_r=k)+γZ_rt+ε; Y comparable fare/yield, T actual rail entry date, route/time effects; compare untreated/not-yet-treated routes.

**Data contract:** corridor × month: actual service entry, journey time, passenger counts, historical fares/capacity, fuel, operator exposures.

**Availability and decision time:** At confirmed public entry or timetable publication for prospective forecasting; use as-known dates and releases.

**Baseline:** Seasonal route demand/fuel regression. **Candidate:** Staggered cohort event study and exposure-weighted panel. **Advanced:** Synthetic control with spillover sensitivity and issuer revenue mapping.

**Evaluation and falsification:** Yield MAE, pretrend/placebo checks, ≥10% MAE improvement; no causal claim if identification fails.

**Risk and negative fixtures:** Rail service endogenous to demand, pandemic breaks, fare datasets and itinerary mix incomplete; public annual report lagged.

**Capacity, economic value and illustrative ROI:** Illustrative only: total 24-month project cost $150k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $60k after 8 months. Lever: $50m illustrative equity risk budget × 12bp annual avoided forecast loss = $60k/year. Base ROI -46.7%, 50% benefit ROI -73.3%, zero benefit −100%; break-even annual benefit $112.5k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.

**Difficulty / production feasibility:** High; low-medium until route histories licensed. **Publication potential:** test First-service-date rail entry improves route-level airline yield forecasts by 10% over seasonal demand and fuel baselines. using reproducible synthetic or licensed evidence, report null outcomes; novelty not established by literature review.

**Public first:**
- [European Commission rail market monitoring](https://transport.ec.europa.eu/transport-modes/rail/market_en) — RMMS data collection and policy links; granular corridor-level fares require separate sourcing.
- [Ninth EU rail market monitoring report](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=celex%3A52025DC0439) — Report primarily covers observations through 2022; no contemporaneous route-level treatment panel.

**Licensed:** Historical route fares, airline schedules and seat capacity; railway timetables. **Permissioned private:** Optional approved issuer route exposure model. Do not commit datasets or private records.

**Proposed reusable stack:** linearmodels,statsmodels,polars. **Novelty versus archive:** Earlier airline jet fuel project concerns input costs; this targets modal demand competition.

[Detailed specification](20-eu-rail-airline-yield/SPEC.md) · [Evaluation](20-eu-rail-airline-yield/EVALS.md)
