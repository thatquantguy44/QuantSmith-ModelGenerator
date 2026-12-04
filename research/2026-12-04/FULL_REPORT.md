# Batch 20 — complete 20-idea research report
December 4, 2026. Research designs only. All benefits/costs and hypotheses are assumptions; source statements are verified page-level descriptions, not findings. Every project carries 14 domain-specific design documents. Rankings in README; no experiments run.

# 01. Index Reconstitution Borrow-Imbalance Event Study
A — Securities finance | US equity lending | Priority 97/100

## Problem and decision
Index membership migrations change passive ownership and potential short demand in different directions; net borrow impact is not known. Reserve or release lendable shares around announced membership changes.

## Falsifiable H1
A signed migration-pressure measure improves five-session loan utilization forecast MAE by at least 10% relative to trailing utilization, with no increase in unfilled eligible locates.
H0: no incremental out-of-sample decision value versus feasible baseline.

## Mathematics
```text
D_i = (Qbuy_i - Qsell_i)/float_i; Qbuy and Qsell are estimated passive shares bought/sold from pre-event AUM and weight changes; regress future utilization change on D_i and pre-event borrow pressure; cap reserved shares at eligible inventory.
``

## Data and clock
Grain: security × announcement vintage × session. Required: Membership list vintage, old/new weights, historical float, shares on loan, available shares, fee, eligible locate requests, prices. At 08:00 ET use previous disseminated membership lists and prior-close loan snapshots; December 4 evening update unavailable this morning; decision before market open. Persist observed_at, published_at, available_at, ingest_at, immutable vintage, source, license, units and timezone; available_at <= decision_at. Missing timestamps block affected evaluation.

## Baseline / model / advanced
- Baseline: Trailing 20-session utilization by security.
- Candidate: Local matched event panel with signed flow proxy and pretrend tests.
- Advanced: Regression discontinuity near index thresholds with heterogeneous effects and uncertainty-aware reservation.
- Evaluation: MAE, utilization calibration, eligible fill rate, net fee opportunity cost.
- Go/no-go: 10% lower MAE on held-out reconstitutions and noninferior eligible fill rate; zero inventory violations.
- Main risk: Index eligibility endogeneity and float changes; AUM proxies not actual flows; sparse independent events.
- Negative tests: Placebo announcements; reverse signed flow; exclude final-list edits from earlier runs.

## Capacity, economics and publication
Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $140k; annual operating benefit after direct incremental execution costs $150k; launch delay 5 months; benefit accrued uniformly for 19 months = $237.5k. Net project ROI=(benefit−cost)/cost=+69.6%; half-benefit sensitivity -15.2%; zero benefit −100%. Lever: incremental net fees. Illustration: $500m eligible inventory × 3 bps annual captured incremental revenue = $150k; actual opportunity capped by verified available shares and fee elasticity. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.
Difficulty: Medium-high. Production feasibility: High conditional on licensed history. Publication potential: Empirical asset-pricing and lending microstructure event study; novelty against papers unproven. Archive comparison: Earlier ETF basket shock estimated creation/redemption supply; here the treatment is announced index migration and passive ownership, not basket settlement. Prior forward reservation addressed committed term demand.

## Source ladder
- [FTSE Russell December reconstitution schedule](https://www.lseg.com/en/media-centre/press-releases/ftse-russell/2026/ftse-russell-announces-december-2026-russell-us-indexes-reconstitution-schedule) — September 1 notice schedules preliminary lists November 13 and effective close December 11, 2026; use only list vintages actually published before a decision. (page checked 2026-12-04).
- [FTSE Russell preliminary reconstitution release](https://www.lseg.com/en/media-centre/press-releases/ftse-russell/2026/ftse-russell-begins-december-2026-semi-annual-russell-us-indexes-reconstitution) — Announces updates after market close November 20, 27 and December 4; December 4 close update is not available at morning cutoff. (page checked 2026-12-04).
Licensed: Licensed historical index weights, AUM estimates, market and stock-loan data. Permissioned: Authorized locate/fill and owner availability history. No raw data downloaded or redistribution rights established; official reference links do not imply sufficient granular data.

Proposed Python: `index_reconstitution_borrow_imbalance` domain package with source adapters, schema, baseline, model, evaluation and CLI; suggested polars, statsmodels, linearmodels, scipy. See [research package](01-index-reconstitution-borrow-imbalance/README.md).

---

# 02. Money-Fund Repo Counterparty Rollover Concentration
A — Securities finance | US money-market funding | Priority 96/100

## Problem and decision
Aggregate repo maturity hides dependence on a small set of cash-investor fund families whose reinvestment may be correlated. Diversify funding sources and prearrange replacement capacity before concentrated external maturities.

## Falsifiable H1
A concentration-adjusted maturity score improves next-report-period funding contraction prediction by 10% over maturity buckets alone.
H0: no incremental out-of-sample decision value versus feasible baseline.

## Mathematics
```text
H_d = sum_g (M_gd/M_d)^2; M_gd is cash supplied by fund family g maturing in bucket d; risk score S_d=M_d*H_d; stress replacement cash <= independently available credit capacity.
``

## Data and clock
Grain: fund series × repo counterparty × disclosed maturity bucket × filing vintage. Required: N-MFP repo holdings, fund family, reported counterparty, maturity, collateral category, fund assets and release timestamp. Use first public accession or later bulk download timestamp; monthly planning only, no real-time rollover prediction. Persist observed_at, published_at, available_at, ingest_at, immutable vintage, source, license, units and timezone; available_at <= decision_at. Missing timestamps block affected evaluation.

## Baseline / model / advanced
- Baseline: Total maturing reported repo dollars by bucket.
- Candidate: Family-clustered rollover regression plus concentration stress.
- Advanced: Hierarchical correlated withdrawal simulator with robust bounds for unidentified affiliations.
- Evaluation: Contraction forecast MAE, concentration, replacement liquidity cost, coverage.
- Go/no-go: 10% MAE improvement; 90% nominal stress interval coverage checked; no unsupported fund-level renewal prediction.
- Main risk: Sparse snapshots omit intervening trades; fund family links imperfect; repo amounts may be reported at different granularity.
- Negative tests: Treat missing family as unknown; simulate same gross maturity with two different concentrations; remove overlapping funds.

## Capacity, economics and publication
Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $180k; annual operating benefit after direct incremental execution costs $200k; launch delay 6 months; benefit accrued uniformly for 18 months = $300.0k. Net project ROI=(benefit−cost)/cost=+66.7%; half-benefit sensitivity -16.7%; zero benefit −100%. Lever: avoided replacement premiums. $1bn assumed funding × 2 bps annual avoidable replacement premium = $200k; only feasible substitute capacity counts. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.
Difficulty: Medium-high. Production feasibility: High for aggregate dashboard; private validation for actions. Publication potential: Funding network concentration and rollover risk; novelty against papers unproven. Archive comparison: Prior repo maturity survival modeled own book mismatches; this models external money-fund investor concentration and rollover correlation.

## Source ladder
- [SEC N-MFP flat files](https://www.sec.gov/data-research/sec-markets-data/dera-form-n-mfp-data-sets) — Monthly money-market fund filings, as filed; quarterly or daily investor flows not implied by these holdings. (page checked 2026-12-04).
- [GLEIF concatenated files](https://www.gleif.org/en/lei-data/gleif-concatenated-file/download-the-concatenated-file) — Level 1, Level 2 and reporting-exception files; accounting parent links are not proof of legal guarantees or netting rights. (page checked 2026-12-04).
- [OFR repo data](https://www.financialresearch.gov/short-term-funding-monitor/datasets/repo/) — Daily aggregated repo rate/volume series; cleared typically one day lag, tri-party two days; suppression and publication holidays. (page checked 2026-12-04).
Licensed: Licensed fund flow and bilateral repo market data. Permissioned: Approved funding counterparty maturity and renewal logs. No raw data downloaded or redistribution rights established; official reference links do not imply sufficient granular data.

Proposed Python: `mmf_repo_rollover_concentration` domain package with source adapters, schema, baseline, model, evaluation and CLI; suggested duckdb, polars, statsmodels, scipy. See [research package](02-mmf-repo-rollover-concentration/README.md).

---

# 03. Collateral Reservation Conservation and Double-Pledge Proof
A — Securities finance | US and European custody/secured finance | Priority 95/100

## Problem and decision
Parallel workflows can reserve the same unencumbered lot before settlement confirmation, even when legal reuse is forbidden. Reject conflicting collateral reservations before release or transfer.

## Falsifiable H1
An event-sourced conservation validator rejects every synthetic unauthorized double-pledge case and cuts false inventory exceptions by 30% versus static balance reconciliation.
H0: no incremental out-of-sample decision value versus feasible baseline.

## Mathematics
```text
For lot i, F_i(t)=B_i(t)-P_i(t)-R_i(t), with B settled owned quantity, P legally encumbered quantity, R outstanding exclusive reservations; require F_i>=0, transitions atomically versioned; permitted reuse separately modeled by rights-specific subledger.
``

## Data and clock
Grain: custody lot × legal account × event ID × sequence. Required: Settled quantity, reservation/pledge/release IDs, ownership, reuse rights, versions, acknowledgments, event times. Before accepting each proposed reservation; only confirmed prior settlement/release events can increase usable balance. Persist observed_at, published_at, available_at, ingest_at, immutable vintage, source, license, units and timezone; available_at <= decision_at. Missing timestamps block affected evaluation.

## Baseline / model / advanced
- Baseline: End-of-day account balance reconciliation.
- Candidate: Serializable event-sourced lot ledger and invariant checker.
- Advanced: Formal state-machine model checking and bounded concurrency fuzzing.
- Evaluation: Unauthorized allocations, false blocks, replay reproducibility, p99 validation latency.
- Go/no-go: Zero unauthorized allocations across adversarial fixtures; >=30% lower false blocks on adjudicated cases; p99 <=100 ms prototype target.
- Main risk: Custody feeds may not expose lot rights; ambiguous acknowledgments; legal reuse must not be inferred.
- Negative tests: Duplicate reserve, concurrent write, late release, partial cancellation and unknown rights must fail closed.

## Capacity, economics and publication
Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $100k; annual operating benefit after direct incremental execution costs $150k; launch delay 4 months; benefit accrued uniformly for 20 months = $250.0k. Net project ROI=(benefit−cost)/cost=+150.0%; half-benefit sensitivity +25.0%; zero benefit −100%. Lever: manual exception and incident savings. Assume 2,000 reviewed exceptions/year × 0.5 hours × $100/hour plus $50k demonstrably avoidable incident cost = $150k/year; no tail-loss monetization without evidence. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.
Difficulty: Medium. Production feasibility: Very high for synthetic control prototype. Publication potential: Formal verification in financial operations; novelty against papers unproven. Archive comparison: Prior reuse-chain stress estimated network capacity; this is a transactional safety invariant for non-reusable owned lots, not contagion.

## Source ladder
- [DTCC rules and procedures](https://www.dtcc.com/legal/rules-and-procedures) — Public reference for custody, settlement and clearing rule documents; not an authorization or participant-level event feed. (page checked 2026-12-04).
- [ICMA repo default FAQ](https://www.icmagroup.org/market-practice-and-regulatory-policy/repo-and-collateral-markets/icma-ercc-publications/frequently-asked-questions-on-repo/26-what-happens-to-repo-in-a-default/) — Describes default valuation choices and netting under GMRA versions; actual contracts and legal review control. (page checked 2026-12-04).
Licensed: Licensed custody reference schemas if required. Permissioned: Approved custody event stream, rights flags, reservation transaction logs. No raw data downloaded or redistribution rights established; official reference links do not imply sufficient granular data.

Proposed Python: `collateral_reservation_conservation` domain package with source adapters, schema, baseline, model, evaluation and CLI; suggested pydantic, hypothesis, duckdb, sqlite3. See [research package](03-collateral-reservation-conservation/README.md).

---

# 04. Fund Securities-Lending Yield Opportunity Attribution
A — Securities finance | US registered funds | Priority 94/100

## Problem and decision
Fund lending revenue relative to assets confounds mandate, portfolio composition, availability and realized securities-loan pricing. Identify which lending programs merit deeper mandate or execution diligence without ranking managers unfairly.

## Falsifiable H1
A composition-adjusted public-fund model reduces out-of-sample annual revenue prediction error by 10% versus AUM-only and produces stable unexplained residuals.
H0: no incremental out-of-sample decision value versus feasible baseline.

## Mathematics
```text
y_f=annual net lending income_f/average NAV_f; yhat_f=alpha_style+sum_i w_fi*beta_bucket(i)+gamma'Z_f; w are disclosed holdings weights, Z reporting covariates; unknown lendability is bounded, not imputed as zero.
``

## Data and clock
Grain: fund series × fiscal year × holding disclosure vintage. Required: Fund holdings and NAV, actual reported lending revenue from applicable annual filings, fund type, fee sharing if disclosed, closures. Annual filing first-public time; holdings snapshots only as publicly available before forecast; validate matching fiscal period and units. Persist observed_at, published_at, available_at, ingest_at, immutable vintage, source, license, units and timezone; available_at <= decision_at. Missing timestamps block affected evaluation.

## Baseline / model / advanced
- Baseline: Style median lending revenue per NAV.
- Candidate: Hierarchical partial pooling and composition-adjusted residuals.
- Advanced: Partial identification of lendable fraction with uncertainty decomposition.
- Evaluation: Weighted MAE, interval coverage, residual stability, matched-style error.
- Go/no-go: 10% MAE improvement in held-out fund families; no attribution to fee or utilization without actual supporting data.
- Main risk: Unobserved restrictions and revenue conventions; N-CEN schema gap; reporting selection and survivorship.
- Negative tests: Delisted funds, zero-report versus missing, fiscal year shift, no-holdings counterfactual.

## Capacity, economics and publication
Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $125k; annual operating benefit after direct incremental execution costs $100k; launch delay 5 months; benefit accrued uniformly for 19 months = $158.3k. Net project ROI=(benefit−cost)/cost=+26.7%; half-benefit sensitivity -36.7%; zero benefit −100%. Lever: verified incremental net lending income. Assume $250m confirmed addressable assets × 4 bps annual incremental net fee = $100k; public residuals alone cannot justify this realization. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.
Difficulty: Medium. Production feasibility: High for exploratory benchmark; conditional for recommendations. Publication potential: Public fund disclosure and lending economics; novelty against papers unproven. Archive comparison: Prior beneficial-owner revenue-sharing optimized contracts and selection bias corrected observed fees; this estimates peer fund-level attribution and uncertainty from public filings.

## Source ladder
- [SEC N-PORT flat files](https://www.sec.gov/data-research/sec-markets-data/form-n-port-data-sets) — Publicly disseminated portfolio filings in quarterly bulk packages; no daily lendable inventory. (page checked 2026-12-04).
- [SEC N-CEN flat files](https://www.sec.gov/data-research/sec-markets-data/form-n-cen-data-sets) — Annual fund reports in quarterly downloads; SEC notes a schema 3.1 coverage gap on this page. (page checked 2026-12-04).
- [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Public submissions and extracted XBRL; filing acceptance/dissemination must be joined to report dates. (page checked 2026-12-04).
Licensed: Licensed fee/utilization market panel and fund classifications. Permissioned: Owner-authorized lendability, fees and split detail for adjudication. No raw data downloaded or redistribution rights established; official reference links do not imply sufficient granular data.

Proposed Python: `fund_lending_yield_attribution` domain package with source adapters, schema, baseline, model, evaluation and CLI; suggested duckdb, pyarrow, pymc, statsmodels. See [research package](04-fund-lending-yield-attribution/README.md).

---

# 05. Treasury Tax-Flow Reserve Drain and Repo Tail Alerts
A — Securities finance | US secured dollar funding | Priority 93/100

## Problem and decision
Treasury cash flows may drain reserve balances, but calendar-only predictors miss the size and timing of tax receipts and outlays. Adjust next-session funding contingency buffer after public cash-flow surprises.

## Falsifiable H1
Release-aligned cash-flow innovations improve upper-quantile repo spread forecasts by 10% versus calendar and lagged spread predictors.
H0: no incremental out-of-sample decision value versus feasible baseline.

## Mathematics
```text
q_tau(s_t+h)=alpha+beta*deltaTGA_t+gamma*reserves_v+theta'X_t; s repo spread in bps, deltaTGA daily net USD cash flow, reserves latest public weekly vintage; no same-day observations; tau=.95.
``

## Data and clock
Grain: publication event × next eligible session. Required: Daily TGA receipts/outlays, H.4.1 reserve vintages, OFR repo rates, policy/calendar controls, bid/ask proxy. DTS ordinarily next-business-day by 16:00 ET; H.4.1 Thursday afternoon; OFR cleared/tri-party lags; next available session only. Persist observed_at, published_at, available_at, ingest_at, immutable vintage, source, license, units and timezone; available_at <= decision_at. Missing timestamps block affected evaluation.

## Baseline / model / advanced
- Baseline: Calendar dummy plus lagged spread quantile.
- Candidate: Quantile regression with flow surprise relative to rolling seasonal expectation.
- Advanced: Mixed-frequency state-space quantile model with structural breaks.
- Evaluation: Pinball loss, coverage, false alarms, economic contingency cost.
- Go/no-go: 10% lower held-out pinball loss and coverage within ±3 percentage points; risk alert only if tradability unverified.
- Main risk: Treasury cash flows endogenous to debt management; reserve data weekly, not intraday; calendar confounding.
- Negative tests: Shift release forward illegally and require rejection; holiday lag; placebo unrelated cash categories.

## Capacity, economics and publication
Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $120k; annual operating benefit after direct incremental execution costs $100k; launch delay 4 months; benefit accrued uniformly for 20 months = $166.7k. Net project ROI=(benefit−cost)/cost=+38.9%; half-benefit sensitivity -30.6%; zero benefit −100%. Lever: reduced contingency funding costs. $1bn contingent funding × 1 bp annual avoided premium = $100k; validate substitute pricing and event frequency. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.
Difficulty: Medium. Production feasibility: High for lag-safe monitoring. Publication potential: Fiscal-monetary plumbing and tail forecasting; novelty against papers unproven. Archive comparison: Prior calendar arbitrage and issuance-dealer capacity used dates or issuance supply; this uses released realized fiscal cash-flow surprises, not advance quarter-end funding.

## Source ladder
- [Treasury Daily Treasury Statement](https://fiscaldata.treasury.gov/datasets/daily-treasury-statement/) — Daily deposits, withdrawals and operating cash; distinguish observation day and release timestamp. (page checked 2026-12-04).
- [Treasury receipts and outlays release timing](https://home.treasury.gov/data/receipts-outlays) — DTS available by 4 pm next business day; no same-day foresight. (page checked 2026-12-04).
- [Federal Reserve H.4.1 release](https://www.federalreserve.gov/releases/h41/about.htm) — Normally released Thursday around 4:30 pm Eastern; weekly reserve information. (page checked 2026-12-04).
- [OFR repo data](https://www.financialresearch.gov/short-term-funding-monitor/datasets/repo/) — Daily aggregated repo rate/volume series; cleared typically one day lag, tri-party two days; suppression and publication holidays. (page checked 2026-12-04).
Licensed: Licensed executable secured funding quotes and intraday reserve proxies. Permissioned: Approved funding buffer costs and executed trades. No raw data downloaded or redistribution rights established; official reference links do not imply sufficient granular data.

Proposed Python: `tax_flow_reserve_drain_repo_tail` domain package with source adapters, schema, baseline, model, evaluation and CLI; suggested statsmodels, pandas, scipy. See [research package](05-tax-flow-reserve-drain-repo-tail/README.md).

---

# 06. Bilateral Repo Default Closeout Valuation Dispersion
A — Securities finance | US/European bilateral repo | Priority 92/100

## Problem and decision
Closeout prices can depend on quote size, availability and timing in stressed markets; a single mid quote may understate valuation uncertainty. Provide an independently reviewed range for contractual closeout amounts and valuation evidence.

## Falsifiable H1
Size-aware executable valuation intervals reduce stressed liquidation pricing error by 15% versus mid marks and retain nominal 90% coverage.
H0: no incremental out-of-sample decision value versus feasible baseline.

## Mathematics
```text
V = sum_i q_i*p_i - cost_i(q_i); q signed quantities, p executable price at valid time and size, cost contractual transaction costs; optimize lower/upper V over authorized quote/valuation set; net only legally valid agreement scope.
``

## Data and clock
Grain: agreement × security × quote timestamp × executable size. Required: Contract version and base currency, positions, quote sizes, timestamps, fills, costs and notice/valuation windows. Freeze contract and information available at authorized valuation time; later fills separate validation labels. Persist observed_at, published_at, available_at, ingest_at, immutable vintage, source, license, units and timezone; available_at <= decision_at. Missing timestamps block affected evaluation.

## Baseline / model / advanced
- Baseline: Last available midpoint with standard spread.
- Candidate: Size-stratified quote interval and constrained signed valuation.
- Advanced: Robust liquidation schedule with liquidity impact and price uncertainty.
- Evaluation: Absolute pricing error, interval coverage, audit evidence completeness.
- Go/no-go: 15% lower error and 85–95% empirical coverage on independent episodes; zero unsupported legal valuations.
- Main risk: Defaults rare; stressed trade sample selection; hypothetical bids not executable; legal terms differ.
- Negative tests: Crossed/stale bids, missing agreement scope, sign reversal, invalid quote size, no market case.

## Capacity, economics and publication
Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $175k; annual operating benefit after direct incremental execution costs $100k; launch delay 7 months; benefit accrued uniformly for 17 months = $141.7k. Net project ROI=(benefit−cost)/cost=-19.0%; half-benefit sensitivity -59.5%; zero benefit −100%. Lever: review efficiency; no assumed trading alpha. Assume 400 independently reviewed valuation cases/year × $250 saved review cost = $100k/year; exclude unobserved default loss gains. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.
Difficulty: High. Production feasibility: Medium pending quote and contract access. Publication potential: Microstructure of stressed closeout valuation; novelty against papers unproven. Archive comparison: Prior wrong-way risk estimated joint default loss; here the decision is valuation evidence conditional on default or rehearsal, not default probability.

## Source ladder
- [ICMA repo default FAQ](https://www.icmagroup.org/market-practice-and-regulatory-policy/repo-and-collateral-markets/icma-ercc-publications/frequently-asked-questions-on-repo/26-what-happens-to-repo-in-a-default/) — Describes default valuation choices and netting under GMRA versions; actual contracts and legal review control. (page checked 2026-12-04).
- [DTCC rules and procedures](https://www.dtcc.com/legal/rules-and-procedures) — Public reference for custody, settlement and clearing rule documents; not an authorization or participant-level event feed. (page checked 2026-12-04).
Licensed: Licensed executable bond/dealer quotes, liquidity and FX histories. Permissioned: Authorized contracts, positions, independent valuation and default/closeout records. No raw data downloaded or redistribution rights established; official reference links do not imply sufficient granular data.

Proposed Python: `repo_closeout_valuation_dispersion` domain package with source adapters, schema, baseline, model, evaluation and CLI; suggested numpy, scipy, cvxpy. See [research package](06-repo-closeout-valuation-dispersion/README.md).

---

# 07. Legal-Parent Concentration Limits under Ownership Uncertainty
A — Securities finance | Global repo and securities lending | Priority 91/100

## Problem and decision
Exposure aggregation by immediate entity can miss parent concentrations; missing GLEIF links do not imply independence. Escalate collateral or counterparty exposure limits robustly across legally plausible group mappings.

## Falsifiable H1
Bound-based parent aggregation detects all seeded hidden group breaches while lowering false escalations 20% against worst-case grouping.
H0: no incremental out-of-sample decision value versus feasible baseline.

## Mathematics
```text
E_g(M)=sum_i M_gi*E_i; M_gi in {0,1} legal-reviewed possible membership, E_i nonnegative exposure; max_M E_g <= limit_g for auto-pass; if lower <= limit < upper, escalate.
``

## Data and clock
Grain: LEI × effective relationship vintage × exposure date. Required: LEI relationship and exception codes, effective/record times, approved limit groups, exposures, legal overrides. Before allocation; use GLEIF snapshot available then and approved effective legal grouping; never infer guarantee from accounting consolidation. Persist observed_at, published_at, available_at, ingest_at, immutable vintage, source, license, units and timezone; available_at <= decision_at. Missing timestamps block affected evaluation.

## Baseline / model / advanced
- Baseline: Immediate LEI limit check plus manual review.
- Candidate: Interval graph grouping and robust limit test.
- Advanced: Mixed-integer assignment bounds with uncertainty provenance.
- Evaluation: Seeded breach recall, false escalations, unknown coverage, solver latency.
- Go/no-go: 100% seeded breach recall; 20% fewer false escalations versus all-unknown-worst-case; zero unapproved automatic passes.
- Main risk: Accounting ownership not legal risk group; orphan/suppressed records; stale links.
- Negative tests: Parent change, missing LEI, multiple plausible parents, invalid guarantee inference.

## Capacity, economics and publication
Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $110k; annual operating benefit after direct incremental execution costs $60k; launch delay 5 months; benefit accrued uniformly for 19 months = $95.0k. Net project ROI=(benefit−cost)/cost=-13.6%; half-benefit sensitivity -56.8%; zero benefit −100%. Lever: manual review efficiency. 2,000 escalations/year × 0.5h × $100/hour = $100k maximum labor pool; assume 60% realized = $60k/year. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.
Difficulty: Medium. Production feasibility: High synthetic; legal review mandatory. Publication potential: Partial identification and entity-risk aggregation; novelty against papers unproven. Archive comparison: Prior cross-book identity reconciler matched transaction identities; this is uncertainty-aware legal group limit aggregation, not matching trades or haircut clusters.

## Source ladder
- [GLEIF concatenated files](https://www.gleif.org/en/lei-data/gleif-concatenated-file/download-the-concatenated-file) — Level 1, Level 2 and reporting-exception files; accounting parent links are not proof of legal guarantees or netting rights. (page checked 2026-12-04).
- [DTCC rules and procedures](https://www.dtcc.com/legal/rules-and-procedures) — Public reference for custody, settlement and clearing rule documents; not an authorization or participant-level event feed. (page checked 2026-12-04).
Licensed: Licensed corporate hierarchy/identifier mapping. Permissioned: Authorized legal group definitions, exposures and limits. No raw data downloaded or redistribution rights established; official reference links do not imply sufficient granular data.

Proposed Python: `legal_parent_concentration_bounds` domain package with source adapters, schema, baseline, model, evaluation and CLI; suggested networkx, scipy, ortools, polars. See [research package](07-legal-parent-concentration-bounds/README.md).

---

# 08. Matched-Book Security-Specific Quantity Gap Control
A — Securities finance | US equity stock-loan intermediation | Priority 90/100

## Problem and decision
Matched loans and borrows can have uneven share quantities despite matching currency and apparent cash exposure. Choose permitted borrow/return adjustments to limit uncovered security-specific share gaps.

## Falsifiable H1
Quantity-gap control lowers stressed replacement costs by 10% versus threshold rebalancing at equal fill and risk limits.
H0: no incremental out-of-sample decision value versus feasible baseline.

## Mathematics
```text
g_i,t=L_i,t-B_i,t-I_i,t; L shares lent, B borrowed, I eligible owned stock; min_u E[c_i*abs(u_i)+k_i*(g_i-u_i)^+] with u feasible return/borrow adjustments; prohibit negative physical availability and mandate violations.
``

## Data and clock
Grain: security × book × decision timestamp. Required: Shares lent/borrowed, owned eligible supply, contractual return rights, borrow quote sizes, restrictions, event timestamps. After confirmed inventory events, before proposed borrow/return; quotes must be executable at action size. Persist observed_at, published_at, available_at, ingest_at, immutable vintage, source, license, units and timezone; available_at <= decision_at. Missing timestamps block affected evaluation.

## Baseline / model / advanced
- Baseline: Fixed maximum uncovered shares per security.
- Candidate: Convex asymmetric replacement cost inventory controller.
- Advanced: Robust multi-period control with borrow supply scenarios and transaction fees.
- Evaluation: Net replacement cost, uncovered duration, fill rate, tail shortage.
- Go/no-go: 10% reduction in replacement cost; no deterioration in fill beyond 1pp; zero unapproved shortfalls.
- Main risk: Borrow quote selection, hidden owner recalls; shared lots double-counted.
- Negative tests: Zero inventory, borrow termination, quote capacity shock, locked restricted stock.

## Capacity, economics and publication
Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $160k; annual operating benefit after direct incremental execution costs $120k; launch delay 6 months; benefit accrued uniformly for 18 months = $180.0k. Net project ROI=(benefit−cost)/cost=+12.5%; half-benefit sensitivity -43.8%; zero benefit −100%. Lever: avoided replacement and overborrow costs. $300m assumed addressable gross matched-book notional × 4 bps annual net gap saving = $120k; ensure no overlapping inventory benefits. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.
Difficulty: High. Production feasibility: Medium-high with private event history. Publication potential: Inventory control with asymmetric financing costs; novelty against papers unproven. Archive comparison: Prior maturity mismatch tracked cash maturity ladder; this controls share-level directional inventory gap independent of repo tenor.

## Source ladder
- [OFR repo data](https://www.financialresearch.gov/short-term-funding-monitor/datasets/repo/) — Daily aggregated repo rate/volume series; cleared typically one day lag, tri-party two days; suppression and publication holidays. (page checked 2026-12-04).
- [DTCC rules and procedures](https://www.dtcc.com/legal/rules-and-procedures) — Public reference for custody, settlement and clearing rule documents; not an authorization or participant-level event feed. (page checked 2026-12-04).
Licensed: Licensed equity borrow fee and availability market data. Permissioned: Approved book quantities, owner eligibility, borrow quotes. No raw data downloaded or redistribution rights established; official reference links do not imply sufficient granular data.

Proposed Python: `matched_book_quantity_gap` domain package with source adapters, schema, baseline, model, evaluation and CLI; suggested cvxpy, numpy, polars. See [research package](08-matched-book-quantity-gap/README.md).

---

# 09. Settlement Cancel/Replace Race Replay
A — Securities finance | US securities financing settlement | Priority 89/100

## Problem and decision
Late cancellation and replacement messages may arrive out of order, producing conflicting obligations or unnecessary exception handling. Quarantine unsafe state transitions before retrying instructions.

## Falsifiable H1
Versioned replay catches every seeded duplicate economic instruction and reduces erroneous retries by at least 25% versus latest-status logic.
H0: no incremental out-of-sample decision value versus feasible baseline.

## Mathematics
```text
s_(t+1)=delta(s_t,e_t,v_t); require v_t=current_version and unique event_id; terminal finality states cannot regress; retry only after acknowledged cancellation or independently confirmed status; one active economic instruction per intent.
``

## Data and clock
Grain: settlement intent × instruction version × event arrival order. Required: Intent ID, version, submitted/acknowledged/cancelled/settled messages, amount, timestamps, terminal flags. Validate at message receipt; use ingestion time for knowledge and authoritative sequence for state; late events replayed without retrospective decisions. Persist observed_at, published_at, available_at, ingest_at, immutable vintage, source, license, units and timezone; available_at <= decision_at. Missing timestamps block affected evaluation.

## Baseline / model / advanced
- Baseline: Latest message status plus manual retry.
- Candidate: Deterministic finite-state event replay and idempotency keys.
- Advanced: Property-based state-machine tests with bounded concurrency model checking.
- Evaluation: Duplicate economic instructions, false blocks, retry precision, p99 latency.
- Go/no-go: Zero duplicated economic obligations across seeded races; >=25% fewer false retries in adjudicated replay; p99 <=100ms prototype.
- Main risk: Venue-specific cancellation semantics; lost acknowledgments; terminal state ambiguity.
- Negative tests: Cancel-after-fill, duplicate ack, reordered replacement, split settlement, disconnected endpoint.

## Capacity, economics and publication
Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $95k; annual operating benefit after direct incremental execution costs $90k; launch delay 3 months; benefit accrued uniformly for 21 months = $157.5k. Net project ROI=(benefit−cost)/cost=+65.8%; half-benefit sensitivity -17.1%; zero benefit −100%. Lever: retry review labor avoided. 4,000 review cases/year × 0.3h × $100/hour = $120k annual ceiling; assume 75% savings = $90k/year. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.
Difficulty: Medium. Production feasibility: Very high for offline fixtures. Publication potential: Distributed systems reliability in post-trade finance; novelty against papers unproven. Archive comparison: Prior settlement graph and partial delivery optimized financial scheduling; this validates cancel/replace message races and idempotency at individual instruction state.

## Source ladder
- [DTCC rules and procedures](https://www.dtcc.com/legal/rules-and-procedures) — Public reference for custody, settlement and clearing rule documents; not an authorization or participant-level event feed. (page checked 2026-12-04).
Licensed: Licensed messaging schemas and sandbox venue simulator. Permissioned: Approved historical settlement messages and reconciled final statuses. No raw data downloaded or redistribution rights established; official reference links do not imply sufficient granular data.

Proposed Python: `settlement_cancel_replace_race` domain package with source adapters, schema, baseline, model, evaluation and CLI; suggested hypothesis, pydantic, sqlite3, pytest. See [research package](09-settlement-cancel-replace-race/README.md).

---

# 10. Hedge-Fund Financing Concentration Partial-Identification Monitor
A — Securities finance | US hedge funds and global dealer financing | Priority 88/100

## Problem and decision
Aggregate leverage and concentration disclosures cannot identify individual bilateral positions, yet point estimates can falsely imply precise stress exposures. Flag periods when aggregate funding vulnerability bounds widen enough to warrant scenario review.

## Falsifiable H1
Distributionally robust aggregate bounds improve coverage of later market stress episodes at equal alert budget versus leverage-only flags.
H0: no incremental out-of-sample decision value versus feasible baseline.

## Mathematics
```text
Given aggregate exposure T and reported concentration bounds, max/min sum_j x_j*z_j subject to x_j>=0, sum x_j=T, concentration and maturity aggregates; z_j stress withdrawal fraction within prespecified scenario bounds; report range, not inferred counterparties.
``

## Data and clock
Grain: public release vintage × aggregate segment × quarter/month. Required: OFR Form PF aggregate leverage/counterparty metrics, SCOOS credit terms, sponsored repo aggregates, stress target. Only monthly/quarterly public release vintage; no bilateral reconstruction or current-position claims. Persist observed_at, published_at, available_at, ingest_at, immutable vintage, source, license, units and timezone; available_at <= decision_at. Missing timestamps block affected evaluation.

## Baseline / model / advanced
- Baseline: Trailing aggregate gross leverage percentile.
- Candidate: Linear/conic partial-identification bounds and stress flag.
- Advanced: Distributionally robust correlated funding scenarios with break detection.
- Evaluation: Stress recall at fixed false alarm rate, bound width, calibration, lead time.
- Go/no-go: 10pp better stress recall at same alert rate over independent holdout episodes or classify inconclusive; no point exposures.
- Main risk: Aggregate definitions change, rare events, mixed frequency and ecological fallacy.
- Negative tests: Two latent allocations with same marginals; wide-bound negative control; missing segment.

## Capacity, economics and publication
Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $130k; annual operating benefit after direct incremental execution costs $55k; launch delay 5 months; benefit accrued uniformly for 19 months = $87.1k. Net project ROI=(benefit−cost)/cost=-33.0%; half-benefit sensitivity -66.5%; zero benefit −100%. Lever: research hours saved. Monitoring efficiency scenario: 8 analysts × 1h/week × 48 weeks × $150 = $57.6k/year ceiling; use $55k annually, no avoided systemic-loss claim. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.
Difficulty: High. Production feasibility: High for public risk monitor; low for individual exposures. Publication potential: Partial identification of nonbank leverage and funding fragility; novelty against papers unproven. Archive comparison: Prior default-fund risk and wrong-way risk were entity-specific loss models; this deliberately bounds what aggregate public financing disclosures can identify.

## Source ladder
- [OFR Hedge Fund Monitor](https://www.financialresearch.gov/hedge-fund-monitor/) — Aggregates Form PF, SCOOS, CFTC and sponsored repo indicators at monthly/quarterly frequencies; not bilateral exposures. (page checked 2026-12-04).
- [Federal Reserve SCOOS](https://www.federalreserve.gov/data/scoos.htm) — Quarterly qualitative financing terms and conditions survey; preserve actual publication dates. (page checked 2026-12-04).
- [September 2026 SCOOS](https://www.federalreserve.gov/data/scoos/scoos-202609.htm) — September survey includes special questions on capital allocation and leverage; survey dates August 11–24; not public until later release. (page checked 2026-12-04).
- [OFR repo data](https://www.financialresearch.gov/short-term-funding-monitor/datasets/repo/) — Daily aggregated repo rate/volume series; cleared typically one day lag, tri-party two days; suppression and publication holidays. (page checked 2026-12-04).
Licensed: Licensed aggregate dealer financing and market stress data. Permissioned: None for public monitoring; approved anonymized aggregates only for internal validation. No raw data downloaded or redistribution rights established; official reference links do not imply sufficient granular data.

Proposed Python: `hedge_fund_funding_concentration_bounds` domain package with source adapters, schema, baseline, model, evaluation and CLI; suggested cvxpy, scipy, pandas. See [research package](10-hedge-fund-funding-concentration-bounds/README.md).

---

# 11. Euro-Area Bank Lending Standards and SME Equity Credit Sensitivity
B — Domestic/global quant | Germany, France, Italy, Spain; European equities and credit | Priority 97/100

## Problem and decision
Country credit tightening differs and small firms' bank-dependence may amplify earnings and downside risks. Adjust country/sector risk budgets for firms dependent on bank credit.

## Falsifiable H1
Credit-standard innovations interacted with pre-period bank-dependence improve next-quarter earnings downside Brier score by 10% over macro controls.
H0: no incremental out-of-sample decision value versus feasible baseline.

## Mathematics
```text
logit P(Y_i,t+1=1)=alpha_c+beta*BLS_ct*bankdep_i,t+gamma'X_i,t; Y negative earnings surprise indicator, BLS net tightening innovation, bankdep lagged bank debt/total debt; weights cap 2% per issuer and turnover budget.
``

## Data and clock
Grain: issuer × country × quarterly release vintage. Required: ECB survey actual/expected standards, balance sheet debt mix, earnings release, rates, sector returns. Use October 27, 2026 Q3 release only after dissemination; firm debt composition available from preceding public filing; next-session earliest action. Persist observed_at, published_at, available_at, ingest_at, immutable vintage, source, license, units and timezone; available_at <= decision_at. Missing timestamps block affected evaluation.

## Baseline / model / advanced
- Baseline: Country and sector macro logistic model.
- Candidate: Hierarchical panel logit with credit supply/demand separation.
- Advanced: Shift-share IV with pre-period exposure and sensitivity to instrument validity.
- Evaluation: Brier score, calibration, earnings risk, net risk-adjusted overlay.
- Go/no-go: 10% Brier improvement and stable effect across held-out countries; report associations if causal assumptions fail.
- Main risk: Credit demand and supply confounded, bank dependence selection, four quarterly observations/year.
- Negative tests: Lead BLS placebo, low-bank-dependence negative control, country holdout.

## Capacity, economics and publication
Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $145k; annual operating benefit after direct incremental execution costs $120k; launch delay 5 months; benefit accrued uniformly for 19 months = $190.0k. Net project ROI=(benefit−cost)/cost=+31.0%; half-benefit sensitivity -34.5%; zero benefit −100%. Lever: portfolio decision value. $100m illustrative overlay × 12 bps annual net decision improvement = $120k, after turnover/FX; no alpha assumed until test. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.
Difficulty: Medium-high. Production feasibility: High for macro risk dashboard. Publication potential: Monetary transmission and heterogeneous firm bank dependence; novelty against papers unproven. Archive comparison: Prior European bank refinancing concerned banks' own liability maturity; this concerns credit supply to nonfinancial borrowers and their equity risk.

## Source ladder
- [ECB bank lending survey](https://www.ecb.europa.eu/stats/ecb_surveys/bank_lending_survey/html/index.en.html) — Quarterly survey includes country indicators, past and expected credit developments. (page checked 2026-12-04).
- [ECB 2026 Q3 BLS](https://www.ecb.europa.eu/stats/ecb_surveys/bank_lending_survey/html/ecb.blssurvey2026q3~c6a731e213.en.html) — October 27 release; country heterogeneity in corporate credit standards is reported. (page checked 2026-12-04).
- [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Public submissions and extracted XBRL; filing acceptance/dissemination must be joined to report dates. (page checked 2026-12-04).
Licensed: Licensed European issuer financials, benchmark and executable returns. Permissioned: Approved risk portfolio only for shadow test. No raw data downloaded or redistribution rights established; official reference links do not imply sufficient granular data.

Proposed Python: `euro_sme_credit_standards` domain package with source adapters, schema, baseline, model, evaluation and CLI; suggested statsmodels, pymc, linearmodels. See [research package](11-euro-sme-credit-standards/README.md).

---

# 12. US Inventory-Sales Disagreement and Earnings Margin Compression
B — Domestic/global quant | US manufacturing, wholesale and retail equities | Priority 96/100

## Problem and decision
Inventory build may signal unsold goods or intentional restocking; sales-adjusted sector data can help distinguish them. Adjust forward earnings margin estimates and flag excess inventory exposure.

## Falsifiable H1
Inventory-to-sales innovation conditional on gross margin and sector composition improves next-quarter margin MAE by 10% over lagged margins.
H0: no incremental out-of-sample decision value versus feasible baseline.

## Mathematics
```text
I_s=delta log(inventory_s/sales_s)-seasonal_expected_s; margin_i,t+1=alpha_i+beta I_s+gamma lagged margin_i+controls; weights fixed at prior sector membership; use nominal deflator sensitivity.
``

## Data and clock
Grain: sector × release month × issuer reporting quarter. Required: Census inventories/sales, QFR financial tables, SEC filing revenue/cost of sales, sector mapping, earnings timestamps. First release date only; September MTIS released November 17; never map quarter-end to availability; issuer fundamentals before decision. Persist observed_at, published_at, available_at, ingest_at, immutable vintage, source, license, units and timezone; available_at <= decision_at. Missing timestamps block affected evaluation.

## Baseline / model / advanced
- Baseline: Trailing issuer gross margin and sector growth.
- Candidate: Mixed-frequency panel regression with sector random effects.
- Advanced: State-space restocking vs involuntary inventory decomposition.
- Evaluation: Margin MAE, directional accuracy, calibration, cost-adjusted overlay.
- Go/no-go: 10% holdout MAE improvement and sign stability across demand regimes; no lookahead.
- Main risk: Nominal price inflation, compositional changes, current-vintage revisions.
- Negative tests: Use placebo future release, inflation shock, delisted issuer, missing COGS.

## Capacity, economics and publication
Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $115k; annual operating benefit after direct incremental execution costs $100k; launch delay 4 months; benefit accrued uniformly for 20 months = $166.7k. Net project ROI=(benefit−cost)/cost=+44.9%; half-benefit sensitivity -27.5%; zero benefit −100%. Lever: earnings-risk decision value. $100m assumed monitored book × 10 bps annual net margin-risk decision value = $100k; turnover and liquidity must be independently costed. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.
Difficulty: Medium. Production feasibility: Very high for public research prototype. Publication potential: Business-cycle inventory and corporate margin transmission; novelty against papers unproven. Archive comparison: Prior XBRL cash conversion was issuer accounting/restatement lineage; this is released aggregate inventory-vs-sales and forward margin dynamics.

## Source ladder
- [Census manufacturing and trade inventories/sales](https://www.census.gov/mtis/current/index.html) — November 17 release reports September activity; monthly nominal sales and inventories, not real quantities. (page checked 2026-12-04).
- [Census historical QFR tables](https://www.census.gov/econ/qfr/hist_financial.html) — Quarterly sector financial statements, historical publication tables. (page checked 2026-12-04).
- [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Public submissions and extracted XBRL; filing acceptance/dissemination must be joined to report dates. (page checked 2026-12-04).
Licensed: Licensed point-in-time sector memberships, consensus earnings and prices. Permissioned: Authorized portfolio and risk attribution only for deployment. No raw data downloaded or redistribution rights established; official reference links do not imply sufficient granular data.

Proposed Python: `us_inventory_sales_margin` domain package with source adapters, schema, baseline, model, evaluation and CLI; suggested duckdb, statsmodels, pandas. See [research package](12-us-inventory-sales-margin/README.md).

---

# 13. Offshore Corporate Issuance Nationality Misclassification Risk
B — Domestic/global quant | Latin America, Asia and developed-market corporate credit | Priority 95/100

## Problem and decision
Residence-based issuance totals can misstate ultimate corporate borrowing when offshore subsidiaries issue international debt. Improve country risk screening by mapping issuer nationality and currency before sovereign/sector credit limits.

## Falsifiable H1
Nationality-adjusted issuance shares improve next-quarter corporate spread-risk forecasts by 10% versus residence aggregates.
H0: no incremental out-of-sample decision value versus feasible baseline.

## Mathematics
```text
gap_c,k=(IDS_nat_c,k-IDS_res_c,k)/max(IDS_nat_c,total,epsilon); k currency, IDS face USD-equivalent with consistent valuation; forecast spread change using lagged gap and controls; no inference of individual hedge.
``

## Data and clock
Grain: country × currency × maturity bucket × vintage quarter. Required: BIS IDS residence/nationality series, maturities, currencies, FX and credit spread proxies, country GDP and rates. Use public BIS vintage release, not reference quarter; next eligible local market decision. Persist observed_at, published_at, available_at, ingest_at, immutable vintage, source, license, units and timezone; available_at <= decision_at. Missing timestamps block affected evaluation.

## Baseline / model / advanced
- Baseline: Residence-only debt ratio and macro controls.
- Candidate: Hierarchical panel local projection using residence-nationality gaps.
- Advanced: Multilevel currency valuation decomposition with robust missing-country shrinkage.
- Evaluation: Spread forecast MAE, rank stability, coverage, hedge-adjusted economic test.
- Go/no-go: 10% out-of-sample MAE improvement and robust results under FX valuation adjustment; no trade without executable spreads.
- Main risk: Nationality is parent domicile not guarantee; FX denomination not unhedged exposure; aggregate face values.
- Negative tests: Offshore conduit scenario, currency valuation shock, zero denominator, no hedge assumption.

## Capacity, economics and publication
Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $160k; annual operating benefit after direct incremental execution costs $120k; launch delay 6 months; benefit accrued uniformly for 18 months = $180.0k. Net project ROI=(benefit−cost)/cost=+12.5%; half-benefit sensitivity -43.8%; zero benefit −100%. Lever: better country credit risk allocation. $150m illustrative credit exposure × 8 bps net annual risk-decision value = $120k; no assumption of access to every market. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.
Difficulty: Medium-high. Production feasibility: High for aggregate dashboard. Publication potential: International corporate funding geography measurement; novelty against papers unproven. Archive comparison: Prior EM external funding fragility used IIP and mismatch; this isolates BIS residence-versus-nationality classification error in corporate bond issuance, not net external balance.

## Source ladder
- [BIS international debt securities](https://data.bis.org/topics/IDS) — Aggregate international debt by residence, issuer nationality, currency and maturity; no holder positions; usage terms apply. (page checked 2026-12-04).
- [BIS bulk data downloads](https://data.bis.org/bulkdownload) — Consolidated and locational banking datasets and debt securities statistics; vintage availability and permitted use require check. (page checked 2026-12-04).
Licensed: Licensed corporate credit spreads, issuer guarantees and curve data. Permissioned: Approved country exposure/risk budget if shadow tested. No raw data downloaded or redistribution rights established; official reference links do not imply sufficient granular data.

Proposed Python: `offshore_issuance_nationality_risk` domain package with source adapters, schema, baseline, model, evaluation and CLI; suggested pandas, statsmodels, pymc. See [research package](13-offshore-issuance-nationality-risk/README.md).

---

# 14. US Regional Propane Inventory Segmentation and Location Basis
B — Domestic/global quant | US Gulf Coast, Midwest, Northeast; commodity spreads | Priority 94/100

## Problem and decision
National propane inventories mask regional shortages and transfer capacity constraints. Size regional price-basis hedges and procurement contingency limits.

## Falsifiable H1
PADD-specific stock surprises conditional on transport proxies improve weekly location-basis MAE by 10% over US aggregate stocks.
H0: no incremental out-of-sample decision value versus feasible baseline.

## Mathematics
```text
B_ab=P_a-P_b; x_a=(stocks_a-seasonal_mean_a)/seasonal_sd_a; Bhat=alpha+beta(x_a-x_b)+gamma transport_proxy; hedge volume <= documented consumption and executable liquidity.
``

## Data and clock
Grain: PADD × weekly release vintage × location quote. Required: EIA regional propane stocks, location price quotes, transport proxy, temperature/calendar controls, revised release snapshots. Use weekly publication timestamp, not week-ending date; hedge after release and quote refresh. Persist observed_at, published_at, available_at, ingest_at, immutable vintage, source, license, units and timezone; available_at <= decision_at. Missing timestamps block affected evaluation.

## Baseline / model / advanced
- Baseline: National stock z-score and seasonal basis.
- Candidate: Location-pair error correction with regional stock shocks.
- Advanced: Physical flow constrained state-space model with latent bottleneck.
- Evaluation: Basis MAE, hedge RMSE, net cost, tail basis risk.
- Go/no-go: 10% lower forecast/hedge error and nonnegative net hedge utility after spreads; block execution without location contracts.
- Main risk: Stocks may not measure usable inventory; pipeline constraints unobserved; seasonal changes.
- Negative tests: Swap PADD labels, no-flow bottleneck, publication lag, zero liquidity.

## Capacity, economics and publication
Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $140k; annual operating benefit after direct incremental execution costs $100k; launch delay 5 months; benefit accrued uniformly for 19 months = $158.3k. Net project ROI=(benefit−cost)/cost=+13.1%; half-benefit sensitivity -43.5%; zero benefit −100%. Lever: reduced regional basis risk. $50m annual hedge exposure × 20 bps net improved basis economics = $100k/year; capacity limited to regional contracts/physical volume. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.
Difficulty: Medium-high. Production feasibility: Medium; quote access required. Publication potential: Spatial commodity economics and inventories; novelty against papers unproven. Archive comparison: Prior oil crack spreads and airline fuel linked refined product supply; this is propane regional inventory segmentation and location basis, not crude/refined margin.

## Source ladder
- [EIA regional propane/propylene weekly stocks](https://www.eia.gov/dnav/pet/pet_stoc_wstk_a_epllpz_saxp_mbbl_w.htm) — Weekly PADD-level inventories in thousand barrels; November 27 observation published later, not on observation date. (page checked 2026-12-04).
- [US Census international trade API](https://www.census.gov/data/developers/data-sets/international-trade.html) — Monthly commodity/port trade tables; key required; release/revision and rights gates. (page checked 2026-12-04).
Licensed: Licensed Mont Belvieu and regional propane quotes/futures, logistics flow data. Permissioned: Approved fuel exposure and contract constraints. No raw data downloaded or redistribution rights established; official reference links do not imply sufficient granular data.

Proposed Python: `propane_regional_basis` domain package with source adapters, schema, baseline, model, evaluation and CLI; suggested statsmodels, scipy, cvxpy. See [research package](14-propane-regional-basis/README.md).

---

# 15. Japan Board Independence Transition and Capital Allocation Persistence
B — Domestic/global quant | Japan equities | Priority 93/100

## Problem and decision
Board independence changes may be cosmetic or correlate with real changes in capital deployment; announcement effects alone are insufficient. Identify governance transitions for fundamental research and risk-adjusted cash-flow monitoring.

## Falsifiable H1
Verified board independence transitions improve next-year capex/return-on-capital forecast MAE by 10% versus prior financials alone.
H0: no incremental out-of-sample decision value versus feasible baseline.

## Mathematics
```text
y_i,t+h=alpha_i+lambda_t+sum_k beta_k 1[event_age=k]+gamma'X; y ROIC or capex intensity, event independence threshold change; use staggered cohort-specific comparisons, pretrend test and fixed risk constraints.
``

## Data and clock
Grain: listed company × governance report version × fiscal period. Required: JPX board composition reports, original publication time, ownership, financials, capex, delisting records, local returns. First visible report after nightly update; archive historical versions, never reconstruct from latest-only search; next local session. Persist observed_at, published_at, available_at, ingest_at, immutable vintage, source, license, units and timezone; available_at <= decision_at. Missing timestamps block affected evaluation.

## Baseline / model / advanced
- Baseline: Lagged ROIC and industry medians.
- Candidate: Staggered matched event study with pretrend diagnostics.
- Advanced: Doubly robust cohort-specific treatment effects and selection sensitivity.
- Evaluation: ROIC/capex MAE, pretrends, effect persistence, net overlay.
- Go/no-go: 10% MAE gain and acceptable pretrends; no causal claim under failed overlap or identification.
- Main risk: Reverse causality; company self-selection, translation lag, JPX latest-version search bias.
- Negative tests: Future director disclosure placebo, unchanged boards, delisted companies, translation mismatch.

## Capacity, economics and publication
Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $135k; annual operating benefit after direct incremental execution costs $80k; launch delay 6 months; benefit accrued uniformly for 18 months = $120.0k. Net project ROI=(benefit−cost)/cost=-11.1%; half-benefit sensitivity -55.6%; zero benefit −100%. Lever: capital allocation research value. $100m hypothetical research coverage × 8 bps annual net decision value = $80k; transaction and FX constraints apply. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.
Difficulty: High. Production feasibility: Medium-high subject to archived Japanese reports. Publication potential: Corporate governance and investment policy; novelty against papers unproven. Archive comparison: Prior Japan buyback credibility focused announced repurchase completion; this tests board independence transitions and long-term operating capital allocation.

## Source ladder
- [JPX governance report search](https://www.jpx.co.jp/english/listing/cg-search/index.html) — Nightly updates; search can suppress earlier reports when newer versions exist, so preserve snapshots or historical filings. (page checked 2026-12-04).
- [JPX listed-company search guide](https://www.jpx.co.jp/english/listing/co-search/01.html) — Governance and disclosure history subject to retention; reconstruct delistings and availability. (page checked 2026-12-04).
Licensed: Licensed Japanese financials, corporate action and market return history. Permissioned: None beyond approved research portfolio for shadow decisions. No raw data downloaded or redistribution rights established; official reference links do not imply sufficient granular data.

Proposed Python: `japan_board_independence_transition` domain package with source adapters, schema, baseline, model, evaluation and CLI; suggested polars, statsmodels, linearmodels. See [research package](15-japan-board-independence-transition/README.md).

---

# 16. Cross-Border Fertilizer Cost Shock and Crop Input Margin
B — Domestic/global quant | Brazil, India and US agricultural commodity/equity exposures | Priority 92/100

## Problem and decision
Crop prices can rise while farmer economics deteriorate because fertilizer input costs move independently. Quantify fertilizer-sensitive crop margins and hedge input/output exposure jointly.

## Falsifiable H1
Lagged fertilizer-cost intensity improves seasonal crop-margin forecast MAE by 10% compared with crop price alone.
H0: no incremental out-of-sample decision value versus feasible baseline.

## Mathematics
```text
M_c=Y_c*P_c-sum_n a_cn*F_n-C_c; Y yield per hectare, P crop price, a nutrient kg/ha, F cost per kg, C other costs; freeze input mix pre-season; hedge lots constrained by exposure and liquidity.
``

## Data and clock
Grain: crop × country × season × release vintage. Required: World Bank fertilizer and crop price series, historical crop input coefficients, harvest/yield, FX, local basis and transport costs. Monthly public price vintage after release; pre-season nutrient weights; annual USDA values not current foreign application rates. Persist observed_at, published_at, available_at, ingest_at, immutable vintage, source, license, units and timezone; available_at <= decision_at. Missing timestamps block affected evaluation.

## Baseline / model / advanced
- Baseline: Crop-price-only margin proxy.
- Candidate: Structural input-output margin scenario with lagged procurement.
- Advanced: Bayesian hierarchical pass-through and stochastic input substitution.
- Evaluation: Margin MAE, hedge ES, sensitivity to input price, FX and yield.
- Go/no-go: 10% improvement with pre-season data; zero invented foreign nutrient quantities; no trading claim absent executable inputs.
- Main risk: World Bank benchmark differs from farmgate cost; annual weights, subsidies and currency distort pass-through.
- Negative tests: Zero fertilizer exposure, outdated price survey rejected, exchange conversion, yield drought.

## Capacity, economics and publication
Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $150k; annual operating benefit after direct incremental execution costs $80k; launch delay 6 months; benefit accrued uniformly for 18 months = $120.0k. Net project ROI=(benefit−cost)/cost=-20.0%; half-benefit sensitivity -60.0%; zero benefit −100%. Lever: improved input/output risk decisions. $40m illustrative agricultural exposure × 20 bps annual net decision benefit = $80k; local contracts and liquidity must be verified. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.
Difficulty: Medium-high. Production feasibility: Medium; local coefficients are a key blocker. Publication potential: Agricultural production economics and hedging; novelty against papers unproven. Archive comparison: Prior monsoon and water/crop basis addressed weather and yield; this studies nutrient cost pass-through and joint input margin, not rainfall.

## Source ladder
- [World Bank commodity prices](https://www.worldbank.org/en/research/commodity-markets) — Monthly/annual Pink Sheet prices; not executable forward quotes. (page checked 2026-12-04).
- [USDA fertilizer use and price documentation](https://www.ers.usda.gov/data-products/fertilizer-use-and-price/documentation-and-data-sources) — Annual use data; historical US fertilizer price survey discontinued in 2014, so use modern price proxies separately. (page checked 2026-12-04).
- [US Census international trade API](https://www.census.gov/data/developers/data-sets/international-trade.html) — Monthly commodity/port trade tables; key required; release/revision and rights gates. (page checked 2026-12-04).
Licensed: Licensed local fertilizer/farmgate quotes and crop futures. Permissioned: Approved procurement exposure or portfolio if shadow-tested. No raw data downloaded or redistribution rights established; official reference links do not imply sufficient granular data.

Proposed Python: `fertilizer_crop_input_margin` domain package with source adapters, schema, baseline, model, evaluation and CLI; suggested numpy, pandas, pymc, cvxpy. See [research package](16-fertilizer-crop-input-margin/README.md).

---

# 17. Global Bank Ultimate-Risk Transfer Divergence
B — Domestic/global quant | Global banking claims, emerging and developed market credit | Priority 91/100

## Problem and decision
Immediate-counterparty geography can differ from ultimate-risk geography, obscuring how guarantees transfer banking exposure. Adjust country stress concentration using both consolidated risk bases without assuming guarantees are complete.

## Falsifiable H1
Ultimate-risk versus immediate-counterparty differences improve out-of-sample country stress loss ranking by 10% over immediate claims alone.
H0: no incremental out-of-sample decision value versus feasible baseline.

## Mathematics
```text
D_c=(U_c-I_c)/max(I_c,epsilon); U and I are comparable consolidated claims on ultimate and immediate risk bases; compute stressed exposure U_c*s_c with country loss scenario s_c; cap allocations, do not treat aggregates as bank positions.
``

## Data and clock
Grain: reporting banking system × counterparty country × quarterly vintage. Required: BIS consolidated banking series by risk basis, claims categories, reporting breaks, currency, sovereign/financial sector spreads. BIS public quarterly release only; verify risk-basis series definitions and same universe before comparison. Persist observed_at, published_at, available_at, ingest_at, immutable vintage, source, license, units and timezone; available_at <= decision_at. Missing timestamps block affected evaluation.

## Baseline / model / advanced
- Baseline: Immediate-counterparty claim share.
- Candidate: Matched series panel with normalized risk-transfer difference.
- Advanced: Robust hierarchical stress model with coverage and reporting-break bounds.
- Evaluation: Country stress rank error, ES scenario sensitivity, coverage.
- Go/no-go: 10% rank-error reduction; no comparison on mismatched universes; report bounds where data missing.
- Main risk: Aggregate reporting breaks, guarantees incomplete, nationality vs residence confusion.
- Negative tests: Mismatched claim sector, zero denominator, reporting-system change, sign inversion.

## Capacity, economics and publication
Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $140k; annual operating benefit after direct incremental execution costs $90k; launch delay 5 months; benefit accrued uniformly for 19 months = $142.5k. Net project ROI=(benefit−cost)/cost=+1.8%; half-benefit sensitivity -49.1%; zero benefit −100%. Lever: risk screening improvement. $150m assumed country risk coverage × 6 bps annual net decision benefit = $90k; no systemic-loss attribution. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.
Difficulty: High. Production feasibility: Medium-high pending comparable risk-basis coverage. Publication potential: International banking risk measurement; novelty against papers unproven. Archive comparison: Prior EM IIP fragility modeled external balance; this evaluates bank risk-transfer geography across consolidated claims, distinct from sovereign funding and corporate IDS issuance.

## Source ladder
- [BIS bulk data downloads](https://data.bis.org/bulkdownload) — Consolidated and locational banking datasets and debt securities statistics; vintage availability and permitted use require check. (page checked 2026-12-04).
- [BIS international debt securities](https://data.bis.org/topics/IDS) — Aggregate international debt by residence, issuer nationality, currency and maturity; no holder positions; usage terms apply. (page checked 2026-12-04).
Licensed: Licensed country/bank credit market spreads and issuer mapping. Permissioned: Authorized country risk limits for shadow use; no client-level attribution. No raw data downloaded or redistribution rights established; official reference links do not imply sufficient granular data.

Proposed Python: `global_bank_ultimate_risk_divergence` domain package with source adapters, schema, baseline, model, evaluation and CLI; suggested pandas, scipy, statsmodels. See [research package](17-global-bank-ultimate-risk-divergence/README.md).

---

# 18. 13F Reported Ownership Crowding and Liquidity Exit Sensitivity
B — Domestic/global quant | US equity long-only institutional ownership | Priority 90/100

## Problem and decision
Common reported ownership can create correlated potential selling, but 13F cannot reveal current positions or intent. Size liquidity-risk budgets for crowded long holdings after disclosures become public.

## Falsifiable H1
Ownership overlap adjusted for filing staleness improves conditional downside liquidity-risk prediction by 10% over institutional ownership percentage.
H0: no incremental out-of-sample decision value versus feasible baseline.

## Mathematics
```text
O_ij=sum_m min(w_mi,w_mj); weights are manager reported long holdings normalized within reported universe; security crowding C_i=sum_j O_ij*liq_risk_j; forecast spread/impact tail; bound participation <=5% ADV illustrative.
``

## Data and clock
Grain: manager × security × accession × public time. Required: 13F original/amended holdings, CUSIP/issuer, corporate actions, manager reporting relationships, market spreads/ADV and delistings. Actual accession dissemination; quarter-end holdings not immediately public; no inferred current shorts; freeze latest available report. Persist observed_at, published_at, available_at, ingest_at, immutable vintage, source, license, units and timezone; available_at <= decision_at. Missing timestamps block affected evaluation.

## Baseline / model / advanced
- Baseline: Institutional ownership share and ADV.
- Candidate: Sparse overlap graph with stale-vintage confidence weights.
- Advanced: Dynamic low-rank ownership overlap and stress propagation bounds.
- Evaluation: Tail loss pinball, market impact prediction, calibration, capacity.
- Go/no-go: 10% lower tail pinball loss after lag controls; no causal forced-sale claim; net risk utility nonnegative.
- Main risk: 13F missing shorts, derivatives and nonreporting institutions; double-counted managers, corporate actions.
- Negative tests: Same gross ownership different overlap, confidential omission, stale amendment, delisted issue.

## Capacity, economics and publication
Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $120k; annual operating benefit after direct incremental execution costs $80k; launch delay 4 months; benefit accrued uniformly for 20 months = $133.3k. Net project ROI=(benefit−cost)/cost=+11.1%; half-benefit sensitivity -44.4%; zero benefit −100%. Lever: liquidity risk and execution planning. $100m illustrative monitored equity book × 8 bps annual avoided impact = $80k; no assumption of realizable sales from old holdings. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.
Difficulty: Medium-high. Production feasibility: High public graph; execution needs quotes. Publication potential: Institutional ownership networks and liquidity risk; novelty against papers unproven. Archive comparison: Prior CFTC positioning concentration was futures categories; this uses delayed manager long equity ownership overlap, not a securities loan supply model.

## Source ladder
- [SEC 13F flat files](https://www.sec.gov/data-research/sec-markets-data/form-13f-data-sets) — Public as-filed reported holdings; cannot observe shorts, intraquarter trades or complete portfolios. (page checked 2026-12-04).
- [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Public submissions and extracted XBRL; filing acceptance/dissemination must be joined to report dates. (page checked 2026-12-04).
Licensed: Licensed market depth, price history, survivorship-free securities mapping. Permissioned: Approved portfolio positions for shadow risk only. No raw data downloaded or redistribution rights established; official reference links do not imply sufficient granular data.

Proposed Python: `13f_ownership_exit_sensitivity` domain package with source adapters, schema, baseline, model, evaluation and CLI; suggested scipy.sparse, polars, duckdb, statsmodels. See [research package](18-13f-ownership-exit-sensitivity/README.md).

---

# 19. Segment Geography Disclosure Change Detector for Equity Risk
B — Domestic/global quant | US and foreign SEC-reporting multinational equities | Priority 89/100

## Problem and decision
Reported regional revenue can change due to reclassification rather than real economic exposure, corrupting factor backtests. Abstain from geographic risk updates when segment definitions change without a reconcilable bridge.

## Falsifiable H1
Evidence-aware geographic exposure reconstruction achieves >=98% extraction precision and reduces false factor exposure changes by 30% vs latest-tag joins.
H0: no incremental out-of-sample decision value versus feasible baseline.

## Mathematics
```text
R_{i,r,t}=sum_j a_{rj,t}rev_{ij,t}; a mapping weight in [0,1], sum_r a=1 for disclosed region segments; unresolved mapping -> interval or abstain; require sum_r R reconciles total disclosed geography within rounding tolerance.
``

## Data and clock
Grain: issuer × filing accession × segment label × fiscal period. Required: 10-K/20-F geography table, taxonomy contexts, amendments, reported totals, prior segment labels and definition passages. First public filing dissemination; prior as-of mapping frozen; later recast values only as new information. Persist observed_at, published_at, available_at, ingest_at, immutable vintage, source, license, units and timezone; available_at <= decision_at. Missing timestamps block affected evaluation.

## Baseline / model / advanced
- Baseline: Latest standardized geography tags with name matching.
- Candidate: Evidence-span extraction and constrained revenue bridge with abstention.
- Advanced: Human-labeled semantic matching with uncertainty calibration and change-point detection.
- Evaluation: Precision, reconciliation error, false exposure changes, coverage.
- Go/no-go: 98% precision; >=30% false-change reduction on blinded labeled filings; >=70% coverage; zero silently unbalanced tables.
- Main risk: Segment labels ambiguous, overlapping geography and customer location, reporting currency, issuer selection.
- Negative tests: Recast prior year, mixed dimension, missing total, overlapping region, prompt injection in filing.

## Capacity, economics and publication
Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $105k; annual operating benefit after direct incremental execution costs $100k; launch delay 4 months; benefit accrued uniformly for 20 months = $166.7k. Net project ROI=(benefit−cost)/cost=+58.7%; half-benefit sensitivity -20.6%; zero benefit −100%. Lever: analyst extraction and reconciliation time. 4,000 filings/year × 0.25h × $100/hour = $100k/year assumed time savings; don't count overlapping XBRL pipeline benefits. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.
Difficulty: Medium. Production feasibility: Very high for public filing prototype. Publication potential: Financial NLP, semantic data lineage and risk factor measurement; novelty against papers unproven. Archive comparison: Prior XBRL cash-conversion lineage handled financial-statement restatements; this specifically resolves geographic segment semantic mapping with mass-balance and abstention.

## Source ladder
- [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Public submissions and extracted XBRL; filing acceptance/dissemination must be joined to report dates. (page checked 2026-12-04).
- [GLEIF concatenated files](https://www.gleif.org/en/lei-data/gleif-concatenated-file/download-the-concatenated-file) — Level 1, Level 2 and reporting-exception files; accounting parent links are not proof of legal guarantees or netting rights. (page checked 2026-12-04).
Licensed: Licensed standardized geographic revenue and market factor data. Permissioned: Approved analyst labels and exposure use cases; no proprietary data in public output. No raw data downloaded or redistribution rights established; official reference links do not imply sufficient granular data.

Proposed Python: `segment_geography_disclosure_change` domain package with source adapters, schema, baseline, model, evaluation and CLI; suggested lxml, pydantic, duckdb, rapidfuzz. See [research package](19-segment-geography-disclosure-change/README.md).

---

# 20. Declared Disaster Exposure and Property Insurer Earnings Jump Risk
B — Domestic/global quant | US listed property/casualty insurers, reinsurance and equity options | Priority 88/100

## Problem and decision
Disaster declarations identify affected jurisdictions but are not insured loss estimates; exposure concentration can inform earnings-risk scenarios. Set research alerts and earnings-event risk budgets for insurers with disclosed geographic exposures.

## Falsifiable H1
Exposure-weighted declaration counts improve next-report catastrophe-loss risk Brier score by 10% relative to nationwide declaration counts.
H0: no incremental out-of-sample decision value versus feasible baseline.

## Mathematics
```text
S_i,t=sum_r w_i,r*D_r,t; w pre-event disclosed premium exposure weights, D first public declaration count adjusted by hazard type; logit P(loss_i>threshold)=alpha+beta S+controls; w>=0,sum<=1, residual unknown exposure explicit.
``

## Data and clock
Grain: insurer × state × declaration vintage × reporting period. Required: FEMA declarations/assistance, insurer disclosed geographic premiums, reported catastrophe loss and announcement times, options prices if licensed. Use first publication snapshot, not incident date; hold exposure weights from pre-event filing; label outcomes only after insurer report. Persist observed_at, published_at, available_at, ingest_at, immutable vintage, source, license, units and timezone; available_at <= decision_at. Missing timestamps block affected evaluation.

## Baseline / model / advanced
- Baseline: Nationwide event count plus trailing loss ratio.
- Candidate: Exposure-weighted hierarchical event classifier.
- Advanced: Partial identification of unknown regional exposure plus severity covariates when approved.
- Evaluation: Brier, calibration, tail earnings error, option hedge economics.
- Go/no-go: 10% Brier improvement; no declaration-to-insured-loss causal assumption; no trading claim without quotes.
- Main risk: Administrative declaration selection, geographic exposure incomplete, policy coverage/reinsurance unknown.
- Negative tests: Zero exposure state, amendment lag, duplicate declaration, severity absent, delisted insurer.

## Capacity, economics and publication
Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $155k; annual operating benefit after direct incremental execution costs $60k; launch delay 7 months; benefit accrued uniformly for 17 months = $85.0k. Net project ROI=(benefit−cost)/cost=-45.2%; half-benefit sensitivity -72.6%; zero benefit −100%. Lever: earnings-risk research value. $60m illustrative insurer risk coverage × 10 bps annual net decision value = $60k; no presumed catastrophic loss avoidance. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.
Difficulty: High. Production feasibility: Medium; exposure and severity data gates. Publication potential: Catastrophe event information and earnings uncertainty; novelty against papers unproven. Archive comparison: Prior municipal insurance withdrawal addressed municipal tax base; this focuses insurer event-level earnings and disclosed exposure, not municipal credit.

## Source ladder
- [FEMA disaster declarations catalog](https://catalog.data.gov/dataset/fema-web-disaster-declarations) — Declaration data are administrative events, not hazard intensity or loss claims; publication lag and amendments matter. (page checked 2026-12-04).
- [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Public submissions and extracted XBRL; filing acceptance/dissemination must be joined to report dates. (page checked 2026-12-04).
Licensed: Licensed insurer catastrophe exposures, reinsurance terms and options history. Permissioned: Approved portfolio positions only if shadowed; no individual insured records. No raw data downloaded or redistribution rights established; official reference links do not imply sufficient granular data.

Proposed Python: `disaster_insurer_earnings_jump` domain package with source adapters, schema, baseline, model, evaluation and CLI; suggested pandas, pymc, statsmodels. See [research package](20-disaster-insurer-earnings-jump/README.md).
