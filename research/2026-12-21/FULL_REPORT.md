# Full research report — Batch 25, December 21, 2026

20 research designs, not empirical results. All economics are assumptions. Public source pages checked; underlying coverage and rights not established. No live data or software tests executed. No current market price asserted.

# 01 — SFT Settlement Clock Ambiguity and False-Fail Classification

**A — Securities finance | US securities finance / cross-border message feeds | Priority 97/100 | Proposal only**

## Problem and value
Local timestamps and business dates can disagree; a false fail can trigger needless replacement or penalties. Decision value: 1,000 resolved false exceptions/year × $115 net avoidable handling cost (hypothetical).

## Hypothesis and mathematics
Detect 100% of seeded ambiguous or invalid clocks and reduce adjudicated false-fail alerts by 25%, with zero missed known genuine fails.

For message m let U(m) be valid UTC instants given zone, offset, fold and versioned business-date rules. Classify late only if min U(m)> cutoff c; timely only if max U(m)<=c; otherwise abstain. Empty U is invalid. c is the message-type cutoff known at decision; never substitute receipt time for finality.

## Data and decision time
Domain fields: message_id, service, message_type, source_zone, offset, fold, local_time, business_date, received_at, finality_at, cutoff_version. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
At each receipt compare only known cutoff notices and confirmed finality messages; later extensions become new versions.

- [Public foundation](https://www.frbservices.org/resources/financial-services/fedwire-securities-resources/fedwire-securities-service-schedule-fedpayments-manager-securities-hours-availability/) — Fedwire publishes message-specific cutoffs and may extend them; historic extensions must be separately archived.
- [Public foundation](https://www.frbservices.org/resources/financial-services/wires/fedwire-funds-service-national-settlement-service-operating-hours/) — Funds business date can start on the preceding calendar day; message-specific schedule applies.
Licensed: Custodian message schemas and calendar history. Permissioned: Approved adjudicated fail logs and timezone metadata.

## Methods and evaluation
Primary gate (preregister): Detect 100% of seeded ambiguous or invalid clocks and reduce adjudicated false-fail alerts by 25%, with zero missed known genuine fails. Metrics: False alert precision/recall, ambiguity abstention, p99 latency. Compare Naive local date plus fixed cutoff vs Typed temporal validator with interval classification vs Property-based replay with tzdb and versioned schedule automaton with identical eligible universe, timestamp and execution constraints; include no-action control when applicable. Use walk-forward folds, embargo overlapping targets, untouched final holdout and time/entity block bootstrap; report confidence intervals and multiplicity-adjusted evidence across tested variants. Reject if primary threshold not met, material hard constraint breach, or performance vanishes under realistic costs. Negative fixtures: DST fold/gap, offset disagreement, Sunday funds business date, late cutoff notice. Shadow mode 30 decision days (or >=2 full release cycles for quarterly/seasonal data plus enough historical independent events), no execution, human adjudication; insufficient sample = BLOCKED.

## Economics and feasibility
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $95k; launch month 3; annual net operating benefit $115k, assumption 1,000 resolved false exceptions/year × $115 net avoidable handling cost. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = +111.8%; 50% realization +5.9%; zero benefit −100%; break-even annual benefit $54.3k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.
Difficulty/feasibility: Medium / high synthetic feasibility. Publication contribution: Formal temporal semantics for settlement classification; academic novelty unproven. Archive distinction: Calendar bridge planned settlement feasibility; this classifies observed messages and ambiguity, not routes.

## Architecture and status
Propose Python adapter, feature builder, baseline/candidate, evaluator and audit manifest using zoneinfo, tzdata, hypothesis, pydantic; shared PIT/source/economics modules. BLOCKED for empirical validation: Custodian message schemas and calendar history; Approved adjudicated fail logs and timezone metadata. No entitlement, data licence, code, dependency lock, model fit, test, shadow run or production deployment verified. Synthetic fixtures may be constructed separately; no financial inference from them.

# 02 — Collateral Concentration Denominator-Cliff Stress

**A — Securities finance | US/EU collateralized financing | Priority 96/100 | Proposal only**

## Problem and value
A compliant issuer weight can breach a cap when unrelated collateral falls or is withdrawn even with unchanged issuer exposure. Decision value: $600m eligible collateral × 2 bp annual net avoided replacement cost (hypothetical).

## Hypothesis and mathematics
Reduce stressed concentration breaches by 15% at equal initial coverage and no higher carrying cost than a 2% tolerance.

For scenario s, w_js=V_js/(sum_i V_is), V_is=q_i P_is (1-h_is) if contract uses haircut-adjusted value; otherwise use contract basis. Choose buffer b_j to minimize carry subject to w_js<=L_j in approved stress set, coverage>=R, no unauthorized assets. Reject zero denominator.

## Data and decision time
Domain fields: lot_id, issuer_id, valuation_basis, price, haircut, concentration_cap, scenario_id, withdrawal_status. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Recompute after confirmed valuations or approved withdrawals; scenario shocks frozen before validation.

- [Public foundation](https://dtcclearning.com/products-and-services/fixed-income-clearing/clearing-fund-management-cfm.html) — FICC deposit/withdrawal/substitution interface is documented; member records are not public.
- [Public foundation](https://www.sec.gov/data-research/sec-markets-data/form-n-port-data-sets) — Quarterly bulk postings of public fund holdings; not loan-level live exposure.
Licensed: Approved price and issuer master. Permissioned: Collateral holdings, legal cap definitions and withdrawal events.

## Methods and evaluation
Primary gate (preregister): Reduce stressed concentration breaches by 15% at equal initial coverage and no higher carrying cost than a 2% tolerance. Metrics: Stress breaches, buffer cost, coverage violations. Compare Static percentage cap check vs Scenario ratio stress and buffer optimizer vs Distributionally robust fractional constraints with joint withdrawals with identical eligible universe, timestamp and execution constraints; include no-action control when applicable. Use walk-forward folds, embargo overlapping targets, untouched final holdout and time/entity block bootstrap; report confidence intervals and multiplicity-adjusted evidence across tested variants. Reject if primary threshold not met, material hard constraint breach, or performance vanishes under realistic costs. Negative fixtures: Unrelated asset shock, zero denominator, haircut basis mismatch. Shadow mode 30 decision days (or >=2 full release cycles for quarterly/seasonal data plus enough historical independent events), no execution, human adjudication; insufficient sample = BLOCKED.

## Economics and feasibility
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $125k; launch month 5; annual net operating benefit $120k, assumption $600m eligible collateral × 2 bp annual net avoided replacement cost. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = +52.0%; 50% realization -24.0%; zero benefit −100%; break-even annual benefit $78.9k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.
Difficulty/feasibility: Medium-high / high synthetic feasibility. Publication contribution: Endogenous denominator risk in collateral controls; academic novelty unproven. Archive distinction: ETF look-through maps issuers; legal-parent bounds map groups; this stresses denominator dynamics holding identity fixed.

## Architecture and status
Propose Python adapter, feature builder, baseline/candidate, evaluator and audit manifest using numpy, scipy, cvxpy, hypothesis; shared PIT/source/economics modules. BLOCKED for empirical validation: Approved price and issuer master; Collateral holdings, legal cap definitions and withdrawal events. No entitlement, data licence, code, dependency lock, model fit, test, shadow run or production deployment verified. Synthetic fixtures may be constructed separately; no financial inference from them.

# 03 — SOMA Loan Extension Persistence and Scarcity Duration

**A — Securities finance | US Treasury securities lending | Priority 95/100 | Proposal only**

## Problem and value
Auction demand alone misses persistence when an existing loan is extended rather than returned. Decision value: $450m hypothetical monitored financing × 2 bp net annual decision value (hypothetical).

## Hypothesis and mathematics
Extension-aware features reduce next-five-business-day issue scarcity forecast pinball loss by 10% over auction-only signals.

Let E_it be observed extension amount, A_it ordinary auction accepted amount and q_it=E_it/(E_it+A_it+epsilon). Quantile regression Q_tau(y_i,t+5)=alpha_i+beta q_it+gamma log(1+A_it)+theta X_it; y is issue-level GC minus special repo rate, bp. No inference of individual borrower identity.

## Data and decision time
Domain fields: CUSIP, operation_type, accepted_par, extension_par, extension_fee, released_at, GC/specific repo rate. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Only after operation results disseminate; exclude exercises and use licensed quotes timestamped before prediction; later labels withheld.

- [Public foundation](https://www.newyorkfed.org/markets/desk-operations/securities-lending) — Operations results include auctions, small-value exercises and extensions; not proof of dealer-level inventory.
- [Public foundation](https://markets.newyorkfed.org/static/docs/markets-api.html) — API documents securities lending and extensions separately.
- [Public foundation](https://www.financialresearch.gov/short-term-funding-monitor/datasets/repo/) — Preliminary 3pm ET; cleared usually one-day lag, triparty two; confidentiality suppression.
Licensed: CUSIP specific repo quotes. Permissioned: Approved desk scarcity alerts and economic capacity.

## Methods and evaluation
Primary gate (preregister): Extension-aware features reduce next-five-business-day issue scarcity forecast pinball loss by 10% over auction-only signals. Metrics: Pinball loss at 0.9, calibration, stable issue holdout. Compare Lagged specialness and ordinary auction demand vs Panel quantile regression with extension share vs Hierarchical duration-state model with interval-censored episodes with identical eligible universe, timestamp and execution constraints; include no-action control when applicable. Use walk-forward folds, embargo overlapping targets, untouched final holdout and time/entity block bootstrap; report confidence intervals and multiplicity-adjusted evidence across tested variants. Reject if primary threshold not met, material hard constraint breach, or performance vanishes under realistic costs. Negative fixtures: Exercise mixed into extensions, zero amounts, missing quotes not zero. Shadow mode 30 decision days (or >=2 full release cycles for quarterly/seasonal data plus enough historical independent events), no execution, human adjudication; insufficient sample = BLOCKED.

## Economics and feasibility
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $105k; launch month 5; annual net operating benefit $90k, assumption $450m hypothetical monitored financing × 2 bp net annual decision value. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = +35.7%; 50% realization -32.1%; zero benefit −100%; break-even annual benefit $66.3k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.
Difficulty/feasibility: Medium / high public monitoring, conditional economics. Publication contribution: Public extension-specific scarcity persistence; academic novelty unproven. Archive distinction: Prior SOMA exercise filtering is input hygiene; this estimates extension persistence after filtering.

## Architecture and status
Propose Python adapter, feature builder, baseline/candidate, evaluator and audit manifest using polars, statsmodels, scipy; shared PIT/source/economics modules. BLOCKED for empirical validation: CUSIP specific repo quotes; Approved desk scarcity alerts and economic capacity. No entitlement, data licence, code, dependency lock, model fit, test, shadow run or production deployment verified. Synthetic fixtures may be constructed separately; no financial inference from them.

# 04 — Shared Settlement-Agent Concentration Stress

**A — Securities finance | US cleared and bilateral repo | Priority 94/100 | Proposal only**

## Problem and value
Different counterparties can depend on the same settlement agent; diversification by legal name may miss common operational constraints. Decision value: 400 avoided delayed obligations × $250 net processing/contingency cost/year (hypothetical).

## Hypothesis and mathematics
Improve recall of observed delayed obligations by 10 percentage points at a fixed alert budget over counterparty-only concentration, with no invented agent links.

For known route weights a_ig>=0 summing to 1, load L_g=sum_i a_ig N_i; scenario delay D_s=sum_i N_i min(1,sum_g a_ig d_gs). Optimize permitted route weights under agent capacity, cost and legal constraints; unknown edges yield bounds not inferred facts.

## Data and decision time
Domain fields: obligation_id, confirmed_agent_id, route_share, notional, capacity, service_status, delay_label. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Agent mappings must be known and authorized before stress date; incident outcomes are labels.

- [Public foundation](https://www.frbservices.org/resources/financial-services/fedwire-securities-resources/fedwire-securities-service-schedule-fedpayments-manager-securities-hours-availability/) — Fedwire publishes message-specific cutoffs and may extend them; historic extensions must be separately archived.
- [Public foundation](https://dtcclearning.com/products-and-services/fixed-income-clearing/clearing-fund-management-cfm.html) — FICC deposit/withdrawal/substitution interface is documented; member records are not public.
Licensed: Public service/provider documentation, licensed reference entity data. Permissioned: Approved settlement route map, incident history and alternative access.

## Methods and evaluation
Primary gate (preregister): Improve recall of observed delayed obligations by 10 percentage points at a fixed alert budget over counterparty-only concentration, with no invented agent links. Metrics: Delay recall at fixed alert rate, weighted delays, route cost. Compare Counterparty notional HHI vs Bipartite confirmed-dependency stress vs Robust flow under correlated capacity outages with identical eligible universe, timestamp and execution constraints; include no-action control when applicable. Use walk-forward folds, embargo overlapping targets, untouched final holdout and time/entity block bootstrap; report confidence intervals and multiplicity-adjusted evidence across tested variants. Reject if primary threshold not met, material hard constraint breach, or performance vanishes under realistic costs. Negative fixtures: Missing agent mapping, double-counted routes, capacity breach. Shadow mode 30 decision days (or >=2 full release cycles for quarterly/seasonal data plus enough historical independent events), no execution, human adjudication; insufficient sample = BLOCKED.

## Economics and feasibility
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $155k; launch month 7; annual net operating benefit $100k, assumption 400 avoided delayed obligations × $250 net processing/contingency cost/year. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = -8.6%; 50% realization -54.3%; zero benefit −100%; break-even annual benefit $109.4k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.
Difficulty/feasibility: High / medium; route data required. Publication contribution: Operational common-factor exposure distinct from credit concentration; academic novelty unproven. Archive distinction: Cyber recovery chose alternative paths after outage; this measures ex ante common-agent dependencies across otherwise diversified names.

## Architecture and status
Propose Python adapter, feature builder, baseline/candidate, evaluator and audit manifest using networkx, scipy, cvxpy; shared PIT/source/economics modules. BLOCKED for empirical validation: Public service/provider documentation, licensed reference entity data; Approved settlement route map, incident history and alternative access. No entitlement, data licence, code, dependency lock, model fit, test, shadow run or production deployment verified. Synthetic fixtures may be constructed separately; no financial inference from them.

# 05 — Securities-Lending Benchmark Self-Inclusion Bias

**A — Securities finance | US/EU equity lending | Priority 93/100 | Proposal only**

## Problem and value
Peer performance can be mechanically compressed if the evaluated lender contributes to its own benchmark. Decision value: 500 annual attribution investigations × $200 net saved effort (hypothetical).

## Hypothesis and mathematics
Leave-one-participant-out benchmark cuts known self-inclusion bias by 50% on independently adjudicated aggregates and improves holdout fee attribution MAE by 10%.

Given weighted mean B=sum_j w_j f_j/W, B_-k=(WB-w_k f_k)/(W-w_k) for W>w_k. Bias B-B_-k; if contributor shares unknown bound using approved maximum weight and fee range; no reconstruction of confidential contributors.

## Data and decision time
Domain fields: security_id, date, fee, weight, approved peer cohort, coverage, own contribution, fee convention. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Peer snapshots as originally disseminated, not revised constituents; exclude evaluated participant only when permitted.

- [Public foundation](https://www.sec.gov/data-research/sec-markets-data/form-n-port-data-sets) — Quarterly bulk postings of public fund holdings; not loan-level live exposure.
- [Public foundation](https://developer.finra.org/docs) — Consolidated short interest dataset available by 4:40pm ET on publication date; not locate request history.
Licensed: Licensed anonymized benchmark and composition metadata. Permissioned: Own approved contribution and benchmark contract rights.

## Methods and evaluation
Primary gate (preregister): Leave-one-participant-out benchmark cuts known self-inclusion bias by 50% on independently adjudicated aggregates and improves holdout fee attribution MAE by 10%. Metrics: Bias, MAE, coverage, uncertainty width. Compare Published aggregate benchmark vs Leave-one-out matched peer estimator vs Partial-identification hierarchical benchmark with contributor uncertainty with identical eligible universe, timestamp and execution constraints; include no-action control when applicable. Use walk-forward folds, embargo overlapping targets, untouched final holdout and time/entity block bootstrap; report confidence intervals and multiplicity-adjusted evidence across tested variants. Reject if primary threshold not met, material hard constraint breach, or performance vanishes under realistic costs. Negative fixtures: Single contributor, unknown weights, cash rebate sign mismatch. Shadow mode 30 decision days (or >=2 full release cycles for quarterly/seasonal data plus enough historical independent events), no execution, human adjudication; insufficient sample = BLOCKED.

## Economics and feasibility
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $120k; launch month 5; annual net operating benefit $100k, assumption 500 annual attribution investigations × $200 net saved effort. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = +31.9%; 50% realization -34.0%; zero benefit −100%; break-even annual benefit $75.8k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.
Difficulty/feasibility: Medium-high / conditional on benchmark rights. Publication contribution: Benchmark contamination and incentive-neutral evaluation; academic novelty unproven. Archive distinction: Prior fee sample-selection adjusts which observations are available; this targets own-contribution mechanical contamination.

## Architecture and status
Propose Python adapter, feature builder, baseline/candidate, evaluator and audit manifest using numpy, polars, statsmodels; shared PIT/source/economics modules. BLOCKED for empirical validation: Licensed anonymized benchmark and composition metadata; Own approved contribution and benchmark contract rights. No entitlement, data licence, code, dependency lock, model fit, test, shadow run or production deployment verified. Synthetic fixtures may be constructed separately; no financial inference from them.

# 06 — Cash-Collateral Reinvestment Downgrade Liquidation Policy

**A — Securities finance | US agency securities lending | Priority 92/100 | Proposal only**

## Problem and value
A downgrade in a reinvestment asset may force a sale or shorten allowed holding horizon; immediate liquidation can impose unnecessary execution losses where rules allow discretion. Decision value: $575m hypothetical affected annual turnover × 2 bp net execution improvement (hypothetical).

## Hypothesis and mathematics
Within approved policy windows reduce stressed liquidation cost by 10% without any mandate or liquidity violation relative to immediate sale.

Choose sales x_it in units; min E[sum_t,i (s_it x_it + eta_i x_it^2)+lambda shortfall_t] with cumulative sales meeting verified disposition deadline D_i, x<=held, cash>=redemption floor, and no purchases of ineligible assets. s is spread cost USD/unit; eta impact USD/unit^2.

## Data and decision time
Domain fields: holding_id, rating event, policy version, position, executable quotes, liquidity needs, approved deadline. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Rating action and rule version must be known at decision; executable bid/offer at sale, not future realized price.

- [Public foundation](https://www.sec.gov/data-research/sec-markets-data/dera-form-n-mfp-data-sets) — Monthly bulk as-filed holdings; late filings can appear in next posting.
- [Public foundation](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Public submission and XBRL APIs; custom disclosures need evidence extraction.
Licensed: Rating history, market depth, instrument terms. Permissioned: Approved cash reinvestment portfolio, mandate and redemption needs.

## Methods and evaluation
Primary gate (preregister): Within approved policy windows reduce stressed liquidation cost by 10% without any mandate or liquidity violation relative to immediate sale. Metrics: Net liquidation cost, mandate violations, stressed cash shortfall. Compare Immediate sale on confirmed downgrade vs Deadline-constrained liquidation schedule vs Stochastic impact and liquidity optimization with identical eligible universe, timestamp and execution constraints; include no-action control when applicable. Use walk-forward folds, embargo overlapping targets, untouched final holdout and time/entity block bootstrap; report confidence intervals and multiplicity-adjusted evidence across tested variants. Reject if primary threshold not met, material hard constraint breach, or performance vanishes under realistic costs. Negative fixtures: Mandatory immediate sale, gap risk, no bids, unavailable exemption. Shadow mode 30 decision days (or >=2 full release cycles for quarterly/seasonal data plus enough historical independent events), no execution, human adjudication; insufficient sample = BLOCKED.

## Economics and feasibility
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $160k; launch month 7; annual net operating benefit $115k, assumption $575m hypothetical affected annual turnover × 2 bp net execution improvement. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = +1.8%; 50% realization -49.1%; zero benefit −100%; break-even annual benefit $112.9k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.
Difficulty/feasibility: High / medium pending rights. Publication contribution: Forced-sale timing under hard mandate constraints; academic novelty unproven. Archive distinction: Cash reinvestment runoff modeled redemptions; this is downgrade-triggered asset disposition conditional on rules.

## Architecture and status
Propose Python adapter, feature builder, baseline/candidate, evaluator and audit manifest using cvxpy, scipy, polars; shared PIT/source/economics modules. BLOCKED for empirical validation: Rating history, market depth, instrument terms; Approved cash reinvestment portfolio, mandate and redemption needs. No entitlement, data licence, code, dependency lock, model fit, test, shadow run or production deployment verified. Synthetic fixtures may be constructed separately; no financial inference from them.

# 07 — Repo Substitution In-Flight Collateral Overlap Cost

**A — Securities finance | US DVP and bilateral repo | Priority 91/100 | Proposal only**

## Problem and value
Replacement collateral may be reserved before original collateral is confirmed released, temporarily increasing encumbrance. Decision value: $550m average annual-equivalent avoidable encumbrance × 2 bp net carry (hypothetical).

## Hypothesis and mathematics
Reduce overlap-value-hours by 15% at equal completed substitutions and zero incremental coverage deficits.

For substitution k, O_k=int max(0,V_old_enc(t)+V_new_enc(t)-R_k(t))dt in USD-hours relative to required encumbrance R; minimize sum_k c_k O_k/(365*24)+transfer fees, c annual opportunity rate. Coverage and authorized release remain hard constraints.

## Data and decision time
Domain fields: substitution_id, original_lot, replacement_lot, reserve/settle/release times, coverage, transfer fee, cutoffs. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Only confirmed release/settlement states and available cutoff rules; no assumed instant swap.

- [Public foundation](https://dtcclearning.com/products-and-services/fixed-income-clearing/gsd/dvp-service/8199-dvp-repo-collateral-substitutions.html) — DVP repo collateral substitution is subject to communication and availability rules.
- [Public foundation](https://dtcclearning.com/products-and-services/fixed-income-clearing/clearing-fund-management-cfm.html) — FICC deposit/withdrawal/substitution interface is documented; member records are not public.
Licensed: Service rules, market carry quotes. Permissioned: Authorized substitution event history and inventory.

## Methods and evaluation
Primary gate (preregister): Reduce overlap-value-hours by 15% at equal completed substitutions and zero incremental coverage deficits. Metrics: Overlap USD-hours, carry cost, completion rate, coverage. Compare First-available replacement and immediate reservation vs Event replay plus feasible start-time optimization vs Scenario scheduling with tail completion times with identical eligible universe, timestamp and execution constraints; include no-action control when applicable. Use walk-forward folds, embargo overlapping targets, untouched final holdout and time/entity block bootstrap; report confidence intervals and multiplicity-adjusted evidence across tested variants. Reject if primary threshold not met, material hard constraint breach, or performance vanishes under realistic costs. Negative fixtures: Late original release, replacement fail, duplicate events, missing finality. Shadow mode 30 decision days (or >=2 full release cycles for quarterly/seasonal data plus enough historical independent events), no execution, human adjudication; insufficient sample = BLOCKED.

## Economics and feasibility
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $130k; launch month 5; annual net operating benefit $110k, assumption $550m average annual-equivalent avoidable encumbrance × 2 bp net carry. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = +34.0%; 50% realization -33.0%; zero benefit −100%; break-even annual benefit $82.1k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.
Difficulty/feasibility: Medium-high / high synthetic, conditional live. Publication contribution: Quantifying path-dependent collateral encumbrance; academic novelty unproven. Archive distinction: Prior lot substitution optimizes asset choice; right valuation prices option at inception; this optimizes transient overlap conditional on replacement.

## Architecture and status
Propose Python adapter, feature builder, baseline/candidate, evaluator and audit manifest using simpy, ortools, polars; shared PIT/source/economics modules. BLOCKED for empirical validation: Service rules, market carry quotes; Authorized substitution event history and inventory. No entitlement, data licence, code, dependency lock, model fit, test, shadow run or production deployment verified. Synthetic fixtures may be constructed separately; no financial inference from them.

# 08 — Locate Request Expiry Censoring and Latent Demand Lifetime

**A — Securities finance | US stock loan | Priority 90/100 | Proposal only**

## Problem and value
Automated expiry is not proof that borrow demand vanished; treating it as cancellation distorts staffing and reservation decisions. Decision value: 2,000 avoidable misreservations × $50 net annual value (hypothetical).

## Hypothesis and mathematics
Competing-risk model reduces 60-minute active-demand Brier score by 10% versus expiry-as-cancel, verified against independent follow-up labels.

T=min(T_fill,T_cancel,T_admin). Model cause-specific hazard lambda_k(t|X)=lambda_0k(t)exp(beta_k X) for fill/cancel; administrative expiry is right censoring only if conditional independence holds, otherwise sensitivity bounds. Active S(t)=exp(-int(sum_k lambda_k)du). Reserve <= authorized inventory.

## Data and decision time
Domain fields: request_id, open_at, explicit_cancel_at, fill_at, administrative_expiry_at, followup_label, requested_qty. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Feature cutoff at request arrival or decision; subsequent reopen and cancellation are labels, not predictors.

- [Public foundation](https://developer.finra.org/docs) — Consolidated short interest dataset available by 4:40pm ET on publication date; not locate request history.
Licensed: Market borrow supply/fee history if licensed. Permissioned: Approved anonymized request lifecycles and independently labeled followups.

## Methods and evaluation
Primary gate (preregister): Competing-risk model reduces 60-minute active-demand Brier score by 10% versus expiry-as-cancel, verified against independent follow-up labels. Metrics: Integrated Brier, calibration, cost-weighted reservation error. Compare Treat expiry as cancellation vs Competing-risk survival with censored requests vs Joint informative censoring model with partial identification with identical eligible universe, timestamp and execution constraints; include no-action control when applicable. Use walk-forward folds, embargo overlapping targets, untouched final holdout and time/entity block bootstrap; report confidence intervals and multiplicity-adjusted evidence across tested variants. Reject if primary threshold not met, material hard constraint breach, or performance vanishes under realistic costs. Negative fixtures: Expiry followed by fill, duplicate request, informative expiry. Shadow mode 30 decision days (or >=2 full release cycles for quarterly/seasonal data plus enough historical independent events), no execution, human adjudication; insufficient sample = BLOCKED.

## Economics and feasibility
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $130k; launch month 6; annual net operating benefit $100k, assumption 2,000 avoidable misreservations × $50 net annual value. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = +15.4%; 50% realization -42.3%; zero benefit −100%; break-even annual benefit $86.7k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.
Difficulty/feasibility: High / medium; public proxy cannot identify lifetimes. Publication contribution: Administrative censoring in demand estimation; academic novelty unproven. Archive distinction: Forward reserve and locate queue fairness used demand as input; this identifies lifetime/censoring rather than allocation.

## Architecture and status
Propose Python adapter, feature builder, baseline/candidate, evaluator and audit manifest using lifelines, scipy, scikit-learn; shared PIT/source/economics modules. BLOCKED for empirical validation: Market borrow supply/fee history if licensed; Approved anonymized request lifecycles and independently labeled followups. No entitlement, data licence, code, dependency lock, model fit, test, shadow run or production deployment verified. Synthetic fixtures may be constructed separately; no financial inference from them.

# 09 — Treasury Reopening Settlement Supply Shock to Specialness

**A — Securities finance | US Treasury repo | Priority 89/100 | Proposal only**

## Problem and value
Auction announcement and settlement expand issue float at different times, potentially changing specific-issue financing scarcity. Decision value: $500m hypothetical financed exposure × 2 bp net annual decision value (hypothetical).

## Hypothesis and mathematics
A settlement-phase reopening model reduces five-day specialness MAE by 10% over age, tenor and lagged specialness alone.

Define x_it=Q_reopen_i/F_i,t-1, known at announcement or auction result as appropriate. Panel local projection y_i,t+h-y_i,t-1=alpha_i+delta_t+beta_h x_it+gamma_h Z_it+epsilon, separate announce, auction, settlement windows; y=GC-specific rate bp. Matched controls exclude overlapping auctions; no causal claim absent pretrends.

## Data and decision time
Domain fields: CUSIP, announcement/result/issue timestamps, offered/accepted par, outstanding float, GC and specific repo quote. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Future settlement calendar known at announcement; accepted amount only after result; settlement completion not assumed before issue.

- [Public foundation](https://www.treasurydirect.gov/auctions/when-auctions-happen/schedule-auction-reopenings/) — Reopening increases outstanding amount under existing CUSIP; auction and issue dates differ.
- [Public foundation](https://www.treasurydirect.gov/auctions/announcements-data-results/announcement-results-press-releases/) — Historical auction announcements/results archive; bidder categories need field verification.
- [Public foundation](https://www.financialresearch.gov/short-term-funding-monitor/datasets/repo/) — Preliminary 3pm ET; cleared usually one-day lag, triparty two; confidentiality suppression.
Licensed: CUSIP repo executable quotes and float reference. Permissioned: Approved financing limits and realized execution costs.

## Methods and evaluation
Primary gate (preregister): A settlement-phase reopening model reduces five-day specialness MAE by 10% over age, tenor and lagged specialness alone. Metrics: MAE, pretrend/placebo, net spread after bid/ask and fees. Compare Age/tenor fixed effects and trailing specialness vs Matched event panel with local projections vs Staggered event study and partial pooling with identical eligible universe, timestamp and execution constraints; include no-action control when applicable. Use walk-forward folds, embargo overlapping targets, untouched final holdout and time/entity block bootstrap; report confidence intervals and multiplicity-adjusted evidence across tested variants. Reject if primary threshold not met, material hard constraint breach, or performance vanishes under realistic costs. Negative fixtures: Anticipation, unscheduled reopening, simultaneous buybacks, no quote. Shadow mode 30 decision days (or >=2 full release cycles for quarterly/seasonal data plus enough historical independent events), no execution, human adjudication; insufficient sample = BLOCKED.

## Economics and feasibility
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $145k; launch month 7; annual net operating benefit $100k, assumption $500m hypothetical financed exposure × 2 bp net annual decision value. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = -2.3%; 50% realization -51.1%; zero benefit −100%; break-even annual benefit $102.4k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.
Difficulty/feasibility: High / medium conditional on issue rates. Publication contribution: Supply shocks using same-CUSIP issuance phases; academic novelty unproven. Archive distinction: Treasury buybacks remove supply; when-issued project handles uncertain commitments; this studies add-on supply on existing issue.

## Architecture and status
Propose Python adapter, feature builder, baseline/candidate, evaluator and audit manifest using linearmodels, statsmodels, polars; shared PIT/source/economics modules. BLOCKED for empirical validation: CUSIP repo executable quotes and float reference; Approved financing limits and realized execution costs. No entitlement, data licence, code, dependency lock, model fit, test, shadow run or production deployment verified. Synthetic fixtures may be constructed separately; no financial inference from them.

# 10 — Post-Maturity Pledge Release Latency and Reuse Readiness

**A — Securities finance | US collateral financing | Priority 88/100 | Proposal only**

## Problem and value
A repo maturity or margin withdrawal request does not ensure that collateral is immediately free for a new transaction. Decision value: 1,000 avoidable replacement/idle incidents × $100 net per year (hypothetical).

## Hypothesis and mathematics
Release-aware forecasts reduce false available inventory by 30% and weighted idle collateral value-hours by 10% at zero unauthorized allocations.

For lot i, T_i=confirmed release time minus eligible maturity/request time. Estimate P(T_i<=h|X). Define available A_i(t)=q_i 1{confirmed legal release by t}; recommendations may forecast readiness but execution requires A_i. Optimize planning cost of idle value-hours plus contingent replacement fees.

## Data and decision time
Domain fields: lot_id, obligation_id, maturity_at, withdrawal_request_at, confirmation_at, restriction_status, balance. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Decision at maturity/request; only final confirmations unlock inventory; late amendments update state prospectively.

- [Public foundation](https://dtcclearning.com/products-and-services/fixed-income-clearing/clearing-fund-management-cfm.html) — FICC deposit/withdrawal/substitution interface is documented; member records are not public.
- [Public foundation](https://dtcclearning.com/products-and-services/fixed-income-clearing/gsd/dvp-service/8199-dvp-repo-collateral-substitutions.html) — DVP repo collateral substitution is subject to communication and availability rules.
Licensed: Custody SLA and market carry curves. Permissioned: Approved custody release logs and legal rights.

## Methods and evaluation
Primary gate (preregister): Release-aware forecasts reduce false available inventory by 30% and weighted idle collateral value-hours by 10% at zero unauthorized allocations. Metrics: Brier, false-ready rate, idle USD-hours, zero illegal allocations. Compare Assume maturity releases collateral vs Survival model plus hard availability state machine vs Semi-Markov release process with constrained preplanning with identical eligible universe, timestamp and execution constraints; include no-action control when applicable. Use walk-forward folds, embargo overlapping targets, untouched final holdout and time/entity block bootstrap; report confidence intervals and multiplicity-adjusted evidence across tested variants. Reject if primary threshold not met, material hard constraint breach, or performance vanishes under realistic costs. Negative fixtures: Maturity without release, rejected withdrawal, collateral reuse rights unclear. Shadow mode 30 decision days (or >=2 full release cycles for quarterly/seasonal data plus enough historical independent events), no execution, human adjudication; insufficient sample = BLOCKED.

## Economics and feasibility
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $115k; launch month 4; annual net operating benefit $100k, assumption 1,000 avoidable replacement/idle incidents × $100 net per year. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = +44.9%; 50% realization -27.5%; zero benefit −100%; break-even annual benefit $69.0k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.
Difficulty/feasibility: Medium / high synthetic, conditional live. Publication contribution: Post-obligation latency as inventory friction; academic novelty unproven. Archive distinction: Prior reservation proof enforces exclusivity; this predicts release latency without relaxing invariant.

## Architecture and status
Propose Python adapter, feature builder, baseline/candidate, evaluator and audit manifest using lifelines, simpy, hypothesis; shared PIT/source/economics modules. BLOCKED for empirical validation: Custody SLA and market carry curves; Approved custody release logs and legal rights. No entitlement, data licence, code, dependency lock, model fit, test, shadow run or production deployment verified. Synthetic fixtures may be constructed separately; no financial inference from them.

# 11 — PJM Capacity Accreditation and Generator Earnings Exposure

**B — Domestic/global quant | US power equities and credit | Priority 97/100 | Proposal only**

## Problem and value
Nameplate MW differs from accredited capacity and clearing revenue; auction announcements alone are not earnings. Decision value: $600m hypothetical monitored utility exposure × 2 bp net annual decision value (hypothetical).

## Hypothesis and mathematics
Accredited-capacity scenarios improve next-year contracted capacity revenue MAE by 10% over nameplate MW × zonal price.

R_i=sum_z MW_i,z^accredited × price_z(USD/MW-day) × eligible days × committed_fraction minus penalties; constrain committed MW<=accredited MW; unknown commitments produce bounds. Compare changes to reported segment revenue, not aggregate equity returns.

## Data and decision time
Domain fields: plant_id, zone, accreditation, delivery_year, auction price, commitment evidence, filing acceptance time. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Freeze public preauction inputs Dec 21; Dec 22 after 4pm ET scheduled result excluded. Only apply to future delivery year, never current revenue.

- [Public foundation](https://www.pjm.com/markets-and-operations/rpm.aspx) — Capacity auction parameters and delivery-year materials; generator-specific economics need separate evidence.
- [Public foundation](https://insidelines.pjm.com/pjm-capacity-auction-for-2029-2030-delivery-year-opens/) — December 9 announcement: 2029/30 auction closed Dec 15; results scheduled Dec 22 after 4pm ET, excluded at Dec 21 cutoff.
- [Public foundation](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Public submission and XBRL APIs; custom disclosures need evidence extraction.
Licensed: Plant-level accreditation, price histories and security returns. Permissioned: Approved exposure mapping and portfolio risk limits.

## Methods and evaluation
Primary gate (preregister): Accredited-capacity scenarios improve next-year contracted capacity revenue MAE by 10% over nameplate MW × zonal price. Metrics: Revenue MAE, interval coverage, mapping precision>=98%. Compare Nameplate MW × zonal clearing price vs Accreditation-adjusted revenue bridge vs Scenario optimization of performance penalties, hedges and resource retirements with identical eligible universe, timestamp and execution constraints; include no-action control when applicable. Use walk-forward folds, embargo overlapping targets, untouched final holdout and time/entity block bootstrap; report confidence intervals and multiplicity-adjusted evidence across tested variants. Reject if primary threshold not met, material hard constraint breach, or performance vanishes under realistic costs. Negative fixtures: Auction result leak, missing award, nameplate/accredited mix, double count contracts. Shadow mode 30 decision days (or >=2 full release cycles for quarterly/seasonal data plus enough historical independent events), no execution, human adjudication; insufficient sample = BLOCKED.

## Economics and feasibility
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $120k; launch month 4; annual net operating benefit $120k, assumption $600m hypothetical monitored utility exposure × 2 bp net annual decision value. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = +66.7%; 50% realization -16.7%; zero benefit −100%; break-even annual benefit $72.0k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.
Difficulty/feasibility: Medium-high / high public scenario, award data conditional. Publication contribution: Capacity accreditation versus energy output in market valuation; academic novelty unproven. Archive distinction: Previous power congestion and weather projects concern energy price; this prices forward capacity remuneration.

## Architecture and status
Propose Python adapter, feature builder, baseline/candidate, evaluator and audit manifest using polars, scipy, statsmodels; shared PIT/source/economics modules. BLOCKED for empirical validation: Plant-level accreditation, price histories and security returns; Approved exposure mapping and portfolio risk limits. No entitlement, data licence, code, dependency lock, model fit, test, shadow run or production deployment verified. Synthetic fixtures may be constructed separately; no financial inference from them.

# 12 — Australian Building Approval-to-Commencement Conversion and Supplier Demand

**B — Domestic/global quant | Australian equities and macro | Priority 96/100 | Proposal only**

## Problem and value
Building approvals need not translate into starts or materials revenue; cancellation and delay vary by building type. Decision value: $500m hypothetical sector exposure × 2 bp annual net decision benefit (hypothetical).

## Hypothesis and mathematics
Cohort conversion model reduces next-two-quarter starts RMSE by 10% versus lagged approvals regression.

Let A_rt approvals cohort; S_rt=sum_{k=0}^K A_r,t-k p_rk + u_rt, p>=0, sum_k p<=1, u captures unmatched series/revisions not assumed cancellations. Exposure F_i=sum_r w_ir S_rt with predetermined weights.

## Data and decision time
Domain fields: region, building_type, approval_count, commencements, completion_count, release_version, issuer geography. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Monthly approvals and quarterly building activity only at first release; Sep-quarter activity scheduled Jan 13 2027 excluded.

- [Public foundation](https://www.abs.gov.au/statistics/industry/building-and-construction/building-approvals-australia) — Historical approval releases; future release dates and revisions must be captured.
- [Public foundation](https://www.abs.gov.au/statistics/industry/building-and-construction/building-activity-australia) — Quarterly activity; September 2026 release scheduled Jan 13 2027; no future results used.
- [Public foundation](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Public submission and XBRL APIs; custom disclosures need evidence extraction.
Licensed: Issuer segments, market returns and construction materials exposure. Permissioned: Approved sector coverage and decision usage.

## Methods and evaluation
Primary gate (preregister): Cohort conversion model reduces next-two-quarter starts RMSE by 10% versus lagged approvals regression. Metrics: RMSE, MAE, cohort mass conservation. Compare Lagged approvals and prior starts vs Constrained distributed-lag cohort model vs Hierarchical state space with cohort attrition and vintage error with identical eligible universe, timestamp and execution constraints; include no-action control when applicable. Use walk-forward folds, embargo overlapping targets, untouched final holdout and time/entity block bootstrap; report confidence intervals and multiplicity-adjusted evidence across tested variants. Reject if primary threshold not met, material hard constraint breach, or performance vanishes under realistic costs. Negative fixtures: Revised approvals, inconsistent units, incomplete quarter, seasonal change. Shadow mode 30 decision days (or >=2 full release cycles for quarterly/seasonal data plus enough historical independent events), no execution, human adjudication; insufficient sample = BLOCKED.

## Economics and feasibility
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $110k; launch month 5; annual net operating benefit $100k, assumption $500m hypothetical sector exposure × 2 bp annual net decision benefit. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = +43.9%; 50% realization -28.0%; zero benefit −100%; break-even annual benefit $69.5k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.
Difficulty/feasibility: Medium / high public prototype. Publication contribution: Cohort conversion of permits into real activity; academic novelty unproven. Archive distinction: German backlog conversion is manufacturing orders; this is residential approval cohort/commencement with physical units.

## Architecture and status
Propose Python adapter, feature builder, baseline/candidate, evaluator and audit manifest using scipy, statsmodels, polars; shared PIT/source/economics modules. BLOCKED for empirical validation: Issuer segments, market returns and construction materials exposure; Approved sector coverage and decision usage. No entitlement, data licence, code, dependency lock, model fit, test, shadow run or production deployment verified. Synthetic fixtures may be constructed separately; no financial inference from them.

# 13 — Japan Foreign Securities Flow Holiday and Sign Harmonization

**B — Domestic/global quant | Japan FX and global rates | Priority 95/100 | Proposal only**

## Problem and value
Weekly cross-border transaction totals vary with trading-day count, reporting coverage and historical sign conventions. Decision value: $425m hypothetical hedge exposure × 2 bp net annual value (hypothetical).

## Hypothesis and mathematics
Calendar- and sign-normalized flow innovations lower one-week USD/JPY realized-volatility RMSE by 10% versus raw weekly flow and volatility history.

Normalize f_t=s_t F_t/n_t where s is published sign convention, n actual eligible business days; z_t=(f_t-rolling median)/MAD with training-only seasonal groups. Fit log RV_t+1=alpha+beta z_t+gamma log RV_t. Reject n=0 or incompatible coverage.

## Data and decision time
Domain fields: report_date, period_start/end, transaction category, flow JPY, sign regime, holiday count, FX observations. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Weekly release after official publication, Dec 17 report available; never use later revisions or full current-week prices.

- [Public foundation](https://www.mof.go.jp/english/policy/international_policy/reference/itn_transactions_in_securities/) — Weekly designated-investor data; Dec 17 2026 release listed; sign convention reversed from Jan 2014.
Licensed: Executable USDJPY/forward quotes. Permissioned: Approved hedge exposures and realized costs.

## Methods and evaluation
Primary gate (preregister): Calendar- and sign-normalized flow innovations lower one-week USD/JPY realized-volatility RMSE by 10% versus raw weekly flow and volatility history. Metrics: RMSE, calibration, holiday holdout and cost sensitivity. Compare Raw weekly net flow plus lagged RV vs Calendar-normalized robust regression vs Hierarchical mixed-frequency investor-type model where available with identical eligible universe, timestamp and execution constraints; include no-action control when applicable. Use walk-forward folds, embargo overlapping targets, untouched final holdout and time/entity block bootstrap; report confidence intervals and multiplicity-adjusted evidence across tested variants. Reject if primary threshold not met, material hard constraint breach, or performance vanishes under realistic costs. Negative fixtures: Pre-2014 sign inversion, holiday shortened week, revision, investor coverage changes. Shadow mode 30 decision days (or >=2 full release cycles for quarterly/seasonal data plus enough historical independent events), no execution, human adjudication; insufficient sample = BLOCKED.

## Economics and feasibility
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $105k; launch month 5; annual net operating benefit $85k, assumption $425m hypothetical hedge exposure × 2 bp net annual value. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = +28.2%; 50% realization -35.9%; zero benefit −100%; break-even annual benefit $66.3k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.
Difficulty/feasibility: Medium / high public prototype. Publication contribution: Calendar-induced measurement error in cross-border flows; academic novelty unproven. Archive distinction: Prior FX intervention and reserve allocation projects focus different actors/flows; this is weekly designated-investor transaction normalization.

## Architecture and status
Propose Python adapter, feature builder, baseline/candidate, evaluator and audit manifest using polars, statsmodels, exchange-calendars; shared PIT/source/economics modules. BLOCKED for empirical validation: Executable USDJPY/forward quotes; Approved hedge exposures and realized costs. No entitlement, data licence, code, dependency lock, model fit, test, shadow run or production deployment verified. Synthetic fixtures may be constructed separately; no financial inference from them.

# 14 — US Duty Drawback Lag and Net Tariff Exposure

**B — Domestic/global quant | US import/export industrial equities | Priority 94/100 | Proposal only**

## Problem and value
Gross duties may overstate net tariff burden when eligible refunds are received with a lag; aggregate trade data cannot establish company claims. Decision value: $500m hypothetical industrial coverage × 2 bp annual net decision benefit (hypothetical).

## Hypothesis and mathematics
Evidence-backed refund bounds improve next-quarter cash-flow margin MAE by 10% over gross tariff proxy, with 98% extraction precision.

Net cash burden C_t=D_t-R_t, R_t=sum_k q_k d_k e_k a_k where d eligible duty per unit, e verified eligible fraction, a observed paid indicator; unknown e/a produce [0, eligible upper bound]. Forecast refund lag separately; never infer entitlement from exports alone.

## Data and decision time
Domain fields: HTS code, tariff rate, import/export aggregates, issuer disclosure, eligible program, refund filing/payment evidence. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Use tariff rules effective and published by decision, original trade releases and filing acceptance; later refunds labels.

- [Public foundation](https://dataweb.usitc.gov/) — Public aggregate trade and tariff data; June revisions and no firm-level transactions.
- [Public foundation](https://cbpcomplaints.cbp.gov/s/article/Article-1152?language=en_US) — Drawback claims require electronic filing; claim eligibility and actual refunds not established by import/export aggregates.
- [Public foundation](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Public submission and XBRL APIs; custom disclosures need evidence extraction.
Licensed: Licensed product-to-company mapping and company financials. Permissioned: Approved issuer research exposure and net cash-flow labels.

## Methods and evaluation
Primary gate (preregister): Evidence-backed refund bounds improve next-quarter cash-flow margin MAE by 10% over gross tariff proxy, with 98% extraction precision. Metrics: Margin MAE, bound coverage, extraction precision. Compare Gross import duty proxy vs Partial-identification net cash burden model vs Hierarchical refund timing model with evidence spans with identical eligible universe, timestamp and execution constraints; include no-action control when applicable. Use walk-forward folds, embargo overlapping targets, untouched final holdout and time/entity block bootstrap; report confidence intervals and multiplicity-adjusted evidence across tested variants. Reject if primary threshold not met, material hard constraint breach, or performance vanishes under realistic costs. Negative fixtures: Ineligible tariff, duplicate claims, retroactive tariff revisions, export not qualifying. Shadow mode 30 decision days (or >=2 full release cycles for quarterly/seasonal data plus enough historical independent events), no execution, human adjudication; insufficient sample = BLOCKED.

## Economics and feasibility
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $135k; launch month 6; annual net operating benefit $100k, assumption $500m hypothetical industrial coverage × 2 bp annual net decision benefit. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = +11.1%; 50% realization -44.4%; zero benefit −100%; break-even annual benefit $90.0k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.
Difficulty/feasibility: High / medium; firm claims usually unavailable. Publication contribution: Tariff cash-flow timing under partial identification; academic novelty unproven. Archive distinction: Trade shock work used export network exposures; this studies refund timing and gross/net duty accounting.

## Architecture and status
Propose Python adapter, feature builder, baseline/candidate, evaluator and audit manifest using polars, scipy, statsmodels; shared PIT/source/economics modules. BLOCKED for empirical validation: Licensed product-to-company mapping and company financials; Approved issuer research exposure and net cash-flow labels. No entitlement, data licence, code, dependency lock, model fit, test, shadow run or production deployment verified. Synthetic fixtures may be constructed separately; no financial inference from them.

# 15 — Korea Insurer K-ICS Transitional-Capital Dependence

**B — Domestic/global quant | Korean insurance equities and credit | Priority 93/100 | Proposal only**

## Problem and value
Reported solvency ratios after transitional relief can mask sensitivity to phase-out or capital composition changes. Decision value: $500m hypothetical insurer exposure × 2 bp annual decision value (hypothetical).

## Hypothesis and mathematics
Transition-adjusted solvency features improve four-quarter capital-action Brier score by 10% versus headline K-ICS alone.

For reported available A and required R, ratio S=A/R. Under independently documented relief effects a,r, S0=(A-a)/(R-r) where R-r>0; if only ranges known, compute bounds; classify future dividend reduction/capital issue using lagged S0 and controls.

## Data and decision time
Domain fields: insurer_id, available_capital, required_capital, relief type and amount, disclosure date, capital action. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Use Dec 10 release for Sep-end ratios only after publication; approved transition schedule frozen by vintage.

- [Public foundation](https://eiec.kdi.re.kr/policy/materialView.do?depth1=L0000&depth2=L0400&device=&num=291092&pg=&pp=&search_txt=&topic=&type=J) — Dec 10 2026 supervisory release summary covers Sep-end insurer K-ICS ratios after transitional measures.
- [Public foundation](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Public submission and XBRL APIs; custom disclosures need evidence extraction.
Licensed: Insurer financial histories and credit prices. Permissioned: Approved portfolio weights and action labels.

## Methods and evaluation
Primary gate (preregister): Transition-adjusted solvency features improve four-quarter capital-action Brier score by 10% versus headline K-ICS alone. Metrics: Brier, interval coverage, capital-action recall. Compare Headline reported solvency ratio vs Bounded transition-adjusted logistic panel vs Hierarchical stress survival with changing relief schedule with identical eligible universe, timestamp and execution constraints; include no-action control when applicable. Use walk-forward folds, embargo overlapping targets, untouched final holdout and time/entity block bootstrap; report confidence intervals and multiplicity-adjusted evidence across tested variants. Reject if primary threshold not met, material hard constraint breach, or performance vanishes under realistic costs. Negative fixtures: Mix before/after relief, denominator zero, retroactive phase-out knowledge. Shadow mode 30 decision days (or >=2 full release cycles for quarterly/seasonal data plus enough historical independent events), no execution, human adjudication; insufficient sample = BLOCKED.

## Economics and feasibility
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $140k; launch month 7; annual net operating benefit $100k, assumption $500m hypothetical insurer exposure × 2 bp annual decision value. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = +1.2%; 50% realization -49.4%; zero benefit −100%; break-even annual benefit $98.8k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.
Difficulty/feasibility: High / medium; translations/issuer data gate. Publication contribution: Capital quality and transitional relief measurement; academic novelty unproven. Archive distinction: Earlier pension liability and bank credit projects are not insurer capital relief; this targets regulatory numerator/denominator transitions.

## Architecture and status
Propose Python adapter, feature builder, baseline/candidate, evaluator and audit manifest using pandas, scipy, statsmodels; shared PIT/source/economics modules. BLOCKED for empirical validation: Insurer financial histories and credit prices; Approved portfolio weights and action labels. No entitlement, data licence, code, dependency lock, model fit, test, shadow run or production deployment verified. Synthetic fixtures may be constructed separately; no financial inference from them.

# 16 — Peru Anchovy Quota Realization and Fishmeal Feed-Cost Risk

**B — Domestic/global quant | Peru fisheries / global aquaculture equities | Priority 92/100 | Proposal only**

## Problem and value
Allowable catch is not realized fishmeal output; closures, catch rates and conversion yields constrain physical supply. Decision value: $425m hypothetical monitored feed-cost exposure × 2 bp net annual value (hypothetical).

## Hypothesis and mathematics
Closure-adjusted supply forecasts improve seasonal fishmeal import-cost MAE by 10% versus quota-only baseline.

Q_real=min(Q_quota,sum_d open_d c_d), F=eta Q_real with eta in physically verified yield range. Forecast landed catch rates c_d, open indicator known at cutoff; future closures scenario draws. Feed cost C_i=Fmeal_price × exposure_i; prices not assumed linear in supply.

## Data and decision time
Domain fields: season, region, quota_version, closure notice time, catch tonnes, yield, fishmeal price, importer exposure. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Use original quota/closure announcements and released catches; no subsequent closure or final catch in features.

- [Public foundation](https://www.gob.pe/institucion/produce/noticias/1373721-produce-autoriza-inicio-de-la-primera-temporada-de-pesca-de-anchoveta-con-una-cuota-de-1-91-millones-de-toneladas) — Apr 1 2026 north-central first-season allowable catch announcement; quota is not realized landings.
- [Public foundation](https://www.gob.pe/institucion/produce/noticias/1384773-produce-fortalece-la-sostenibilidad-de-la-anchoveta-mediante-monitoreo-en-tiempo-real-y-cierres-preventivos) — Apr 28 notice discusses adaptive temporary closures and reported landings; preserve announcement versions.
- [Public foundation](https://dataweb.usitc.gov/) — Public aggregate trade and tariff data; June revisions and no firm-level transactions.
Licensed: Fishmeal spot/contracts and feed company consumption. Permissioned: Approved commodity hedging constraints/exposures.

## Methods and evaluation
Primary gate (preregister): Closure-adjusted supply forecasts improve seasonal fishmeal import-cost MAE by 10% versus quota-only baseline. Metrics: Supply MAE, import-cost MAE, mass-balance violations. Compare Announced quota × historical average yield vs Constrained cumulative catch state model vs Stochastic seasonal closure and yield model with identical eligible universe, timestamp and execution constraints; include no-action control when applicable. Use walk-forward folds, embargo overlapping targets, untouched final holdout and time/entity block bootstrap; report confidence intervals and multiplicity-adjusted evidence across tested variants. Reject if primary threshold not met, material hard constraint breach, or performance vanishes under realistic costs. Negative fixtures: Quota change, juvenile closure, unit mismatch, missing catch not zero. Shadow mode 30 decision days (or >=2 full release cycles for quarterly/seasonal data plus enough historical independent events), no execution, human adjudication; insufficient sample = BLOCKED.

## Economics and feasibility
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $135k; launch month 7; annual net operating benefit $85k, assumption $425m hypothetical monitored feed-cost exposure × 2 bp net annual value. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = -10.8%; 50% realization -55.4%; zero benefit −100%; break-even annual benefit $95.3k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.
Difficulty/feasibility: High / medium public physical research. Publication contribution: Quota realization and policy-driven physical supply bounds; academic novelty unproven. Archive distinction: Nickel processing focuses conversion capacity; this examines renewable harvest quotas and adaptive closures.

## Architecture and status
Propose Python adapter, feature builder, baseline/candidate, evaluator and audit manifest using scipy, statsmodels, polars; shared PIT/source/economics modules. BLOCKED for empirical validation: Fishmeal spot/contracts and feed company consumption; Approved commodity hedging constraints/exposures. No entitlement, data licence, code, dependency lock, model fit, test, shadow run or production deployment verified. Synthetic fixtures may be constructed separately; no financial inference from them.

# 17 — Canadian Grain Rail Car-Cycle Congestion and Prairie Basis

**B — Domestic/global quant | Canada grain / rail equities | Priority 91/100 | Proposal only**

## Problem and value
Rail car circulation time can limit throughput even with adequate grain stocks; aggregate exports may miss transport bottlenecks. Decision value: $450m hypothetical annual exposure × 2 bp net decision value (hypothetical).

## Hypothesis and mathematics
Car-cycle-derived throughput pressure improves next-month prairie cash-to-futures basis MAE by 10% versus inventory/seasonality.

K_t=N_t q/T_t tonnes/day, N available cars, q tonnes/car, T cycle days; slack G_t=max(0,D_t-K_t). Regress basis on lagged G and storage/price controls; bound K if N or q unavailable; no inference of shipment availability from allocated cars alone.

## Data and decision time
Domain fields: crop_week, reported car cycles, cars in service or proxy, load factor, shipments, stocks, regional cash prices. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Use published weekly/monthly reports; Dec 16 week 18 release is eligible; never interpolate unpublished weeks backward.

- [Public foundation](https://www.grainmonitor.ca/) — Dec 16 2026 weekly update for crop week 18 lists inventories, rail allocation and shipments; archive original release.
Licensed: Licensed cash bids, futures, freight and car data. Permissioned: Approved hedging volume and execution costs.

## Methods and evaluation
Primary gate (preregister): Car-cycle-derived throughput pressure improves next-month prairie cash-to-futures basis MAE by 10% versus inventory/seasonality. Metrics: MAE, directional basis error, regime robustness, net hedge costs. Compare Seasonal basis and regional inventory model vs Physical throughput proxy and error correction vs Queueing/state-space model with uncertain available fleet with identical eligible universe, timestamp and execution constraints; include no-action control when applicable. Use walk-forward folds, embargo overlapping targets, untouched final holdout and time/entity block bootstrap; report confidence intervals and multiplicity-adjusted evidence across tested variants. Reject if primary threshold not met, material hard constraint breach, or performance vanishes under realistic costs. Negative fixtures: Weather disruption, double-counted cars, cycle zero, crop-year rollover. Shadow mode 30 decision days (or >=2 full release cycles for quarterly/seasonal data plus enough historical independent events), no execution, human adjudication; insufficient sample = BLOCKED.

## Economics and feasibility
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $125k; launch month 6; annual net operating benefit $90k, assumption $450m hypothetical annual exposure × 2 bp net decision value. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = +8.0%; 50% realization -46.0%; zero benefit −100%; break-even annual benefit $83.3k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.
Difficulty/feasibility: Medium-high / high aggregate prototype; basis licensing. Publication contribution: Transport capacity cycle versus inventory; academic novelty unproven. Archive distinction: Earlier wheat inspections and shipping connectivity used trade flow; this isolates rolling equipment productivity.

## Architecture and status
Propose Python adapter, feature builder, baseline/candidate, evaluator and audit manifest using polars, statsmodels, scipy; shared PIT/source/economics modules. BLOCKED for empirical validation: Licensed cash bids, futures, freight and car data; Approved hedging volume and execution costs. No entitlement, data licence, code, dependency lock, model fit, test, shadow run or production deployment verified. Synthetic fixtures may be constructed separately; no financial inference from them.

# 18 — American Option Dividend Assignment Liquidity Risk

**B — Domestic/global quant | US equity options | Priority 90/100 | Proposal only**

## Problem and value
Short option exposure may turn into a stock and cash obligation before expiry; moneyness alone misses dividend incentives and allocation uncertainty. Decision value: $500m hypothetical option-related liquidity exposure × 2 bp net annual value (hypothetical).

## Hypothesis and mathematics
Dividend-aware exercise hazard cuts unexpected assignment cash-flow RMSE by 10% at fixed hedge carry versus moneyness rule.

For call, exercise advantage A=(S-K)^+-C_cont where C_cont from dividend-aware tree; estimate p=logit^{-1}(beta0+beta1 A+beta2 days_to_ex). For short n contracts multiplier m, assigned Q=m Binomial(n,p) is initial approximation; cash/stock obligations by side; optimize liquidity buffer under ES constraint, allow clustered assignment.

## Data and decision time
Domain fields: contract_id, style, strike, expiry, multiplier, spot, dividend announcement/version, executable quote, exercise/assignment outcome. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Dividend only after announced; option quotes before cutoff; actual assignment delivered later used only as outcome.

- [Public foundation](https://www.optionseducation.org/optionsoverview/exercising-options) — American-style contracts may be exercised before expiration; dividend and broker cutoff matter.
- [Public foundation](https://www.optionseducation.org/referencelibrary/faq/options-assignment) — Assignment is not deterministically inferable from moneyness; clearing and firm allocation differ.
Licensed: Historical option surfaces and dividends. Permissioned: Approved assignment and inventory records plus liquidity budget.

## Methods and evaluation
Primary gate (preregister): Dividend-aware exercise hazard cuts unexpected assignment cash-flow RMSE by 10% at fixed hedge carry versus moneyness rule. Metrics: Brier, cash-flow RMSE, ES breach, carry. Compare ITM and days-to-expiry threshold vs Dividend-adjusted tree plus calibrated hazard vs Hierarchical clustered assignment distribution and robust liquidity buffer with identical eligible universe, timestamp and execution constraints; include no-action control when applicable. Use walk-forward folds, embargo overlapping targets, untouched final holdout and time/entity block bootstrap; report confidence intervals and multiplicity-adjusted evidence across tested variants. Reject if primary threshold not met, material hard constraint breach, or performance vanishes under realistic costs. Negative fixtures: European exercise style, special dividend adjustment, early exercise despite OTM, correlated assignment. Shadow mode 30 decision days (or >=2 full release cycles for quarterly/seasonal data plus enough historical independent events), no execution, human adjudication; insufficient sample = BLOCKED.

## Economics and feasibility
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $145k; launch month 7; annual net operating benefit $100k, assumption $500m hypothetical option-related liquidity exposure × 2 bp net annual value. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = -2.3%; 50% realization -51.1%; zero benefit −100%; break-even annual benefit $102.4k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.
Difficulty/feasibility: High / medium assignment data gate. Publication contribution: Linking exercise economics to operational cash risk; academic novelty unproven. Archive distinction: Prior volatility and dispersion work focuses hedge pricing; this addresses realized assignment obligations.

## Architecture and status
Propose Python adapter, feature builder, baseline/candidate, evaluator and audit manifest using numpy, scipy, statsmodels; shared PIT/source/economics modules. BLOCKED for empirical validation: Historical option surfaces and dividends; Approved assignment and inventory records plus liquidity budget. No entitlement, data licence, code, dependency lock, model fit, test, shadow run or production deployment verified. Synthetic fixtures may be constructed separately; no financial inference from them.

# 19 — Treasury Auction Bidder-Allotment Surprise and Curve Hedge

**B — Domestic/global quant | US rates | Priority 89/100 | Proposal only**

## Problem and value
Bid-to-cover can obscure shifts across bidder classifications; reported allocations may not identify ultimate owners. Decision value: $450m hypothetical eligible hedge exposure × 2 bp annual net value (hypothetical).

## Hypothesis and mathematics
Composition surprise improves next-session duration-neutral curve shock RMSE by 10% over auction tail and bid-to-cover alone.

Let w_k=A_k/sum_j A_j for mutually exclusive competitive allotments; z=w-E_train[w|tenor,size,calendar]; regress delta y_hedged=beta'z+gamma tail+epsilon. Enforce sum w=1, hedge weights satisfy DV01 neutrality and position bounds. Bidder categories are not investor nationality.

## Data and decision time
Domain fields: auction_id, tenor, offering, competitive category accepted amounts, result time, when-issued price, curve quotes. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
At official result dissemination; when-issued reference quote strictly pre-result; execute only next feasible quote.

- [Public foundation](https://www.treasurydirect.gov/auctions/announcements-data-results/announcement-results-press-releases/) — Historical auction announcements/results archive; bidder categories need field verification.
- [Public foundation](https://www.treasurydirect.gov/auctions/when-auctions-happen/schedule-auction-reopenings/) — Reopening increases outstanding amount under existing CUSIP; auction and issue dates differ.
Licensed: When-issued quotes and intraday executable yield curves. Permissioned: Approved hedge constraints and costs.

## Methods and evaluation
Primary gate (preregister): Composition surprise improves next-session duration-neutral curve shock RMSE by 10% over auction tail and bid-to-cover alone. Metrics: RMSE, tail risk, transaction-cost-adjusted hedge error. Compare Tail, bid-to-cover and lagged curve vs Composition residual ridge/local projection vs Compositional log-ratio hierarchical panel with regime changes with identical eligible universe, timestamp and execution constraints; include no-action control when applicable. Use walk-forward folds, embargo overlapping targets, untouched final holdout and time/entity block bootstrap; report confidence intervals and multiplicity-adjusted evidence across tested variants. Reject if primary threshold not met, material hard constraint breach, or performance vanishes under realistic costs. Negative fixtures: Noncompetitive included in denominator, classification changes, result timestamp leak. Shadow mode 30 decision days (or >=2 full release cycles for quarterly/seasonal data plus enough historical independent events), no execution, human adjudication; insufficient sample = BLOCKED.

## Economics and feasibility
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $125k; launch month 6; annual net operating benefit $90k, assumption $450m hypothetical eligible hedge exposure × 2 bp annual net value. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = +8.0%; 50% realization -46.0%; zero benefit −100%; break-even annual benefit $83.3k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.
Difficulty/feasibility: Medium-high / high public descriptive, trading gated. Publication contribution: Bidder-composition innovation and rates price discovery; academic novelty unproven. Archive distinction: Dealer intermediation capacity targets repo supply; this targets post-auction curve risk with bidder composition.

## Architecture and status
Propose Python adapter, feature builder, baseline/candidate, evaluator and audit manifest using statsmodels, scipy, polars; shared PIT/source/economics modules. BLOCKED for empirical validation: When-issued quotes and intraday executable yield curves; Approved hedge constraints and costs. No entitlement, data licence, code, dependency lock, model fit, test, shadow run or production deployment verified. Synthetic fixtures may be constructed separately; no financial inference from them.

# 20 — Bilateral Portfolio Position Valuation Residual and Flow Bounds

**B — Domestic/global quant | Global developed/emerging equity and bond allocation | Priority 88/100 | Proposal only**

## Problem and value
Changes in international portfolio positions mix valuation, currency, transactions and other adjustments; treating changes as flows misstates exposure. Decision value: $425m hypothetical monitored international exposure × 2 bp annual decision benefit (hypothetical).

## Hypothesis and mathematics
Valuation-aware residual improves next-report-period external equity/debt exposure forecast MAE by 10% versus raw position changes.

For bilateral position P_ab,t in reporting currency, residual F*=P_t-P_t-1(1+r_local)(1+r_fx); r are compatible asset and FX returns, not exact holdings returns. Bound F* across plausible duration/asset mixes; other adjustments remain unidentified. Aggregate only non-overlapping economy pairs.

## Data and decision time
Domain fields: holder_economy, issuer_economy, asset_class, position, valuation_currency, release_vintage, return proxies. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Use semiannual/annual observations only after IMF publication; December 2025 availability update Oct 7 2026; returns within reference window known at report publication.

- [Public foundation](https://data.imf.org/en/Datasets/PIP) — Former CPIS: bilateral portfolio positions by equity/debt type; December 2025 availability update Oct 7 2026; positions not flows.
- [Public foundation](https://www.mof.go.jp/english/policy/international_policy/reference/itn_transactions_in_securities/) — Weekly designated-investor data; Dec 17 2026 release listed; sign convention reversed from Jan 2014.
Licensed: Country total return indices, sovereign bond duration and FX. Permissioned: Approved country exposure and decision usage.

## Methods and evaluation
Primary gate (preregister): Valuation-aware residual improves next-report-period external equity/debt exposure forecast MAE by 10% versus raw position changes. Metrics: Position forecast MAE, interval coverage, aggregation reconciliation. Compare Raw position change and lagged position vs Valuation-adjusted bounded residual panel vs Hierarchical holdings return decomposition with interval uncertainty with identical eligible universe, timestamp and execution constraints; include no-action control when applicable. Use walk-forward folds, embargo overlapping targets, untouched final holdout and time/entity block bootstrap; report confidence intervals and multiplicity-adjusted evidence across tested variants. Reject if primary threshold not met, material hard constraint breach, or performance vanishes under realistic costs. Negative fixtures: Mirror double counting, FX sign, missing positions, offshore residence versus nationality. Shadow mode 30 decision days (or >=2 full release cycles for quarterly/seasonal data plus enough historical independent events), no execution, human adjudication; insufficient sample = BLOCKED.

## Economics and feasibility
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $130k; launch month 6; annual net operating benefit $85k, assumption $425m hypothetical monitored international exposure × 2 bp annual decision benefit. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = -1.9%; 50% realization -51.0%; zero benefit −100%; break-even annual benefit $86.7k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.
Difficulty/feasibility: High / high public structural analysis; flow attribution limited. Publication contribution: Partial identification of cross-border position changes; academic novelty unproven. Archive distinction: Prior COFER is official FX reserve allocation; offshore issuance nationality is liabilities; this addresses bilateral investor portfolio assets valuation residual.

## Architecture and status
Propose Python adapter, feature builder, baseline/candidate, evaluator and audit manifest using numpy, scipy, statsmodels, polars; shared PIT/source/economics modules. BLOCKED for empirical validation: Country total return indices, sovereign bond duration and FX; Approved country exposure and decision usage. No entitlement, data licence, code, dependency lock, model fit, test, shadow run or production deployment verified. Synthetic fixtures may be constructed separately; no financial inference from them.
