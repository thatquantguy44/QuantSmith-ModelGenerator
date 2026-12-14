# Complete research proposals — December 14, 2026
All financial outcomes are hypothetical. No empirical findings, trade recommendations or deployed software. Refer to each folder for detailed research and AI contracts.

## 01 — Repo Novation Leg-Level Exposure Transition
**01 · Repo Novation Leg-Level Exposure Transition** (A — Securities finance; US Treasury repo; priority 97/100)

Problem: A transaction-level cleared flag hides differences between start and end leg guarantee timing. Decision/value: Recognize exposure only after the applicable leg-level guarantee event. H1: Leg-aware recognition eliminates seeded premature offsets and reduces adjudicated false exposure alerts 20%.

Formulation: E(t)=Σ_l max(V_l(t)-C_l(t),0)·1{g_l(t)=0}; l=leg, V/C=USD replacement value/collateral, g=approved guarantee effective flag. Cleared exposure reported separately; no double counting.

Data/time: leg_id, original counterparty, CCP acceptance, effective guarantee, collateral and rejection events; action before exposure report using received and effective clocks. Baseline: trade-level cleared flag. Candidate: event-sourced leg guarantee state machine. Advanced: SMT verification of permissible transitions. Gate: zero seeded premature offsets; ≥20% fewer false alerts at unchanged recall. Risk: novation terms differ by product; unmatched acceptance cannot imply guarantee. Difficulty/feasibility: medium/high synthetic; live blocked. Publication direction: Formal verification of financial exposure states. Novelty: Distinct from netting opinion expiry and duplicate-margin access: guarantee transition per leg.

Hypothetical 24-month total project expenditure $110k (engineering, data, maintenance); annual incremental benefit $120k net of direct implementation/execution frictions; launch delay 4 months. Driver: 600 avoidable investigations × $200 net each/year. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=+81.8%; at half benefit -9.1%; at zero benefit −100%; annual break-even $66.0k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.

Sources: [DTCC Sponsored Service](https://www.dtcc.com/products-and-services/clearing-settlement-services/fixed-income-clearing-corporation-ficc/government-securities-division-gsd/sponsored-service). Licensed: clearing message specifications and event history. Permissioned: approved clearing acknowledgments and legal scope. Tools (proposed): duckdb,polars,z3-solver,hypothesis.

## 02 — Custody Account Inventory Fragmentation Shadow Price
**02 · Custody Account Inventory Fragmentation Shadow Price** (A — Securities finance; US and EU custody; priority 96/100)

Problem: Aggregate inventory may be in the wrong settlement account despite sufficient total stock. Decision/value: Decide whether to preposition holdings across authorized same-market accounts. H1: Account-aware allocation cuts transfer and missed-delivery costs 10% against aggregate availability.

Formulation: min Σ_ab k_ab x_ab + Σ_b p_b u_b; x=shares moved, u=unmet shares, k/p=USD per share; balances plus inflows−outflows≥0, transfers only approved and settled by cutoff.

Data/time: account/security balance, permitted transfer path, cutoff, settlement confirmation and obligation; as-of before daily transfer window. Baseline: aggregate security FIFO with reactive transfer. Candidate: time-expanded min-cost flow. Advanced: robust multi-period flow with uncertain settlement duration. Gate: ≥10% net cost reduction; no unauthorized transfers or new misses. Risk: account segregation and collateral rights cannot be inferred. Difficulty/feasibility: medium-high/high synthetic. Publication direction: Inventory fragmentation and constrained network flows. Novelty: Not ADR conversion or calendar bridging: account-level fungibility within a market.

Hypothetical 24-month total project expenditure $125k (engineering, data, maintenance); annual incremental benefit $120k net of direct implementation/execution frictions; launch delay 5 months. Driver: $600m eligible annual transfer notional × 2 bp avoidable cost. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=+52.0%; at half benefit -24.0%; at zero benefit −100%; annual break-even $78.9k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.

Sources: [Federal Reserve Fedwire Securities assessment](https://www.federalreserve.gov/paymentsystems/fedsecs_compliance.htm); [ICMA collateral management FAQ](https://www.icmagroup.org/market-practice-and-regulatory-policy/repo-and-collateral-markets/icma-ercc-publications/frequently-asked-questions-on-repo/20-how-do-repo-parties-ensure-they-have-enough-collateral/rss). Licensed: custodian tariffs, transfer latency history. Permissioned: authorized account balances and permissions. Tools (proposed): ortools,networkx,simpy,polars.

## 03 — ETF Collateral Look-Through Issuer Concentration
**03 · ETF Collateral Look-Through Issuer Concentration** (A — Securities finance; US and European noncash collateral; priority 95/100)

Problem: Fund-level collateral labels may hide overlapping constituent issuer exposures. Decision/value: Evaluate collateral concentration subject to contractual look-through rules. H1: Look-through bounds detect all seeded concentration breaches and cut false flags 15%.

Formulation: X_j=Σ_i v_i w_ij; v=USD collateral value, w=issuer weight; enforce X_j≤L_j when agreement requires; uncertain weights in bounded simplex; report worst-case X_j.

Data/time: fund holding vintage and disclosure time, collateral lots, issuer mapping, approved limits; decide before acceptance; stale holdings remain intervals. Baseline: direct instrument issuer classification. Candidate: sparse exposure matrix with missing-weight bounds. Advanced: robust linear program across uncertain holdings. Gate: 100% seeded breach recall; ≥15% fewer false positives; reconcile weights. Risk: fund holdings lag, derivatives and cash complicate look-through. Difficulty/feasibility: medium/high for synthetic. Publication direction: Concentration partial identification for collateral. Novelty: Different from correlation-cluster haircuts and legal-parent loan concentration: constituent exposures.

Hypothetical 24-month total project expenditure $100k (engineering, data, maintenance); annual incremental benefit $90k net of direct implementation/execution frictions; launch delay 4 months. Driver: 500 manual cases × $180 net/year. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=+50.0%; at half benefit -25.0%; at zero benefit −100%; annual break-even $60.0k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.

Sources: [SEC N-PORT data](https://www.sec.gov/data-research/sec-markets-data/form-n-port-data-sets); [ICMA collateral management FAQ](https://www.icmagroup.org/market-practice-and-regulatory-policy/repo-and-collateral-markets/icma-ercc-publications/frequently-asked-questions-on-repo/20-how-do-repo-parties-ensure-they-have-enough-collateral/rss). Licensed: timely constituent and entity master feeds. Permissioned: approved collateral eligibility and concentration agreements. Tools (proposed): scipy,cvxpy,polars.

## 04 — When-Issued Treasury Forward-Start Repo Allocation Risk
**04 · When-Issued Treasury Forward-Start Repo Allocation Risk** (A — Securities finance; US Treasury primary market; priority 94/100)

Problem: Pre-auction financing commitments may exceed the security quantity ultimately obtained. Decision/value: Set feasible forward-start repo quantity before auction allocation is known. H1: Chance-constrained forward commitments reduce expected replacement loss 10% without reducing filled volume more than 2%.

Formulation: min_q E[c_s(q-A)^+ + c_o(A-q)^+]; q/A=committed and awarded USD face; c=USD cost per face dollar; q≤approved limit; P(q>A+available substitute)≤ε.

Data/time: auction announcement and result release, own bid/allocation, forward repo quote, issue-day inventory; decision strictly before result. Baseline: fixed fraction of requested auction size. Candidate: empirical quantile allocation with asymmetric losses. Advanced: distributionally robust stochastic programming. Gate: ≥10% cost reduction; fill rate noninferiority within 2pp. Risk: public auction results do not reveal own awards; endogenous bids. Difficulty/feasibility: high/medium conditional. Publication direction: Primary-market award uncertainty and secured commitments. Novelty: Not dealer capacity or futures delivery reservation: uncertain own auction award.

Hypothetical 24-month total project expenditure $140k (engineering, data, maintenance); annual incremental benefit $100k net of direct implementation/execution frictions; launch delay 7 months. Driver: $500m annual eligible commitments × 2 bp net. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=+1.2%; at half benefit -49.4%; at zero benefit −100%; annual break-even $98.8k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.

Sources: [Treasury auction data](https://fiscaldata.treasury.gov/datasets/treasury-securities-auctions-data/treasury-securities-auctions-data). Licensed: when-issued executable repo and Treasury quote history. Permissioned: approved bid, allocation and inventory logs. Tools (proposed): numpy,scipy,cvxpy.

## 05 — Daylight Overdraft Cost Attribution for SFT Settlement
**05 · Daylight Overdraft Cost Attribution for SFT Settlement** (A — Securities finance; US Fedwire-linked settlement; priority 93/100)

Problem: Gross settlement cash use does not measure marginal intraday overdraft cost. Decision/value: Assign scarce intraday credit costs to financing settlement obligations. H1: Path-aware marginal cost improves allocation reconciliation and lowers avoidable overdraft expense 5%.

Formulation: C=∫ r(t)[-B(t)-H(t)]^+dt; B=USD cash balance, H=eligible collateralized/free credit amount, r=USD per USD-time; apply approved cap and fee function; ΔC_i=C(all)-C(without i) as diagnostic not additive.

Data/time: timestamped payment and securities settlement cash flows, collateralized capacity, approved tariff; compute after events, optimize before next queue cutoff. Baseline: pro rata gross payment amount. Candidate: time-ordered path reconstruction and marginal counterfactual. Advanced: sampled Shapley allocation with event feasible scenarios. Gate: reconcile total cost within 1%; ≥5% reduction in simulated controllable fee. Risk: actual intraday pricing policy and legal eligibility not established by historical page. Difficulty/feasibility: medium-high/high synthetic. Publication direction: Marginal liquidity cost attribution. Novelty: Not queue buffer optimization or initial margin attribution: time-integrated overdraft tariff.

Hypothetical 24-month total project expenditure $120k (engineering, data, maintenance); annual incremental benefit $100k net of direct implementation/execution frictions; launch delay 5 months. Driver: $2m hypothetical annual controllable liquidity costs × 5%. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=+31.9%; at half benefit -34.0%; at zero benefit −100%; annual break-even $75.8k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.

Sources: [Federal Reserve Fedwire Securities assessment](https://www.federalreserve.gov/paymentsystems/fedsecs_compliance.htm). Licensed: current correspondent/credit tariffs and settlement data. Permissioned: approved intraday account cash and caps. Tools (proposed): numpy,polars,simpy.

## 06 — Fixed-Term Securities Loan Break-Fee Pricing
**06 · Fixed-Term Securities Loan Break-Fee Pricing** (A — Securities finance; US and UK equity lending; priority 92/100)

Problem: Negotiated break fees may misprice borrower early return rights on fixed-term loans. Decision/value: Quote term fee and authorized break premium versus open lending. H1: Option-adjusted break prices reduce holdout realized contribution forecast MAE 10%.

Formulation: V=E[∫_0^τ qf(t)dt + K(τ)1{τ<T}−C(τ)]; q=shares or dollar notional consistent with f, τ=return time, K=USD break fee, C=cost; τ limited by contract and T.

Data/time: signed term, break schedule, quote date, fee and return completion histories; estimate only from contracts available at quote. Baseline: fixed-term premium using historical mean life. Candidate: competing-risk survival with contract payoff. Advanced: joint fee and termination hazard with real-option valuation. Gate: ≥10% lower net contribution MAE; calibrated termination Brier. Risk: termination right, recall and borrower behavior endogenous. Difficulty/feasibility: high/medium. Publication direction: Contract optionality and endogenous term duration. Novelty: Unlike evergreen repo termination or borrower return scheduling, quote fixed-term break compensation.

Hypothetical 24-month total project expenditure $150k (engineering, data, maintenance); annual incremental benefit $120k net of direct implementation/execution frictions; launch delay 7 months. Driver: $400m average eligible term book × 3 bp annual net. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=+13.3%; at half benefit -43.3%; at zero benefit −100%; annual break-even $105.9k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.

Sources: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces); [SEC N-PORT data](https://www.sec.gov/data-research/sec-markets-data/form-n-port-data-sets). Licensed: term loan fee and borrow benchmark histories. Permissioned: authorized agreements and historical term loan returns. Tools (proposed): lifelines,pymc,numpy.

## 07 — Repo Collateral Substitution Right Option Premium
**07 · Repo Collateral Substitution Right Option Premium** (A — Securities finance; US and European repo; priority 91/100)

Problem: Quoted financing rates may ignore the value of a contractual future substitution right. Decision/value: Price a substitution right at origination, not choose individual swaps after inception. H1: Option premium improves realized total economics forecast 10% versus ignoring rights.

Formulation: O=E[C_hold−min_a C_a] with no-action available (same scenario and feasible action set); USD cost difference discounted across allowable times; substitute only if coverage, eligibility and consent satisfied.

Data/time: agreement right and notice period, eligible collateral state, forward carry, substitution fee and observed quotes; freeze initial information before trade. Baseline: same rate for optional and nonoptional deals. Candidate: scenario option value with constrained exercise. Advanced: least-squares Monte Carlo and robust eligibility scenarios. Gate: ≥10% lower cost forecast MAE; option value≥0 under free exercise. Risk: counterfactual quotes sparse; rights may be conditional or costly. Difficulty/feasibility: high/medium. Publication direction: Embedded collateral options. Novelty: Not prior lot-level substitution optimizer: ex ante right valuation and quote.

Hypothetical 24-month total project expenditure $155k (engineering, data, maintenance); annual incremental benefit $90k net of direct implementation/execution frictions; launch delay 7 months. Driver: $600m eligible average notional × 1.5 bp annual net. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=-17.7%; at half benefit -58.9%; at zero benefit −100%; annual break-even $109.4k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.

Sources: [ICMA collateral management FAQ](https://www.icmagroup.org/market-practice-and-regulatory-policy/repo-and-collateral-markets/icma-ercc-publications/frequently-asked-questions-on-repo/20-how-do-repo-parties-ensure-they-have-enough-collateral/rss). Licensed: executable collateral carry and rates. Permissioned: authorized repo agreements and substitution histories. Tools (proposed): numpy,scipy,cvxpy.

## 08 — SFT Confirmation Unit and Quotation Semantics Validator
**08 · SFT Confirmation Unit and Quotation Semantics Validator** (A — Securities finance; US and international SFT; priority 90/100)

Problem: Equivalent confirmations encode rates, price units, haircut conventions and day basis differently. Decision/value: Reject ambiguous units before downstream valuation or matching. H1: Typed financial semantics catch every seeded unit mismatch and cut false breaks 25%.

Formulation: N_cash=N_face·p/u·(1−h); p=quoted price in units u per par; h=approved fractional haircut; r_bps=r_decimal×10^4; reject incompatible currencies/conventions; use Decimal.

Data/time: paired confirmation fields and versioned schema plus approved convention definitions; validate at receipt before booking. Baseline: string/field equality. Candidate: typed units and dimensional normalization. Advanced: SMT equivalence plus evidence-assisted schema mapping. Gate: 100% seeded unit error detection; ≥25% lower false breaks. Risk: normalization cannot override ambiguous legal terms. Difficulty/feasibility: medium/very high synthetic. Publication direction: Dimensional correctness of financial data contracts. Novelty: Different from identity reconciliation, invoice accrual and rate amendments: prebooking semantic validation.

Hypothetical 24-month total project expenditure $85k (engineering, data, maintenance); annual incremental benefit $90k net of direct implementation/execution frictions; launch delay 3 months. Driver: 900 manual breaks × $100 net each/year. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=+85.3%; at half benefit -7.4%; at zero benefit −100%; annual break-even $48.6k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.

Sources: [ICMA collateral management FAQ](https://www.icmagroup.org/market-practice-and-regulatory-policy/repo-and-collateral-markets/icma-ercc-publications/frequently-asked-questions-on-repo/20-how-do-repo-parties-ensure-they-have-enough-collateral/rss); [DTCC Sponsored Service](https://www.dtcc.com/products-and-services/clearing-settlement-services/fixed-income-clearing-corporation-ficc/government-securities-division-gsd/sponsored-service). Licensed: message schemas and standard definitions where licensed. Permissioned: approved synthetic-to-real confirmation mappings. Tools (proposed): pydantic,pint,z3-solver,hypothesis.

## 09 — Exclusive Securities-Lending Mandate Bid Valuation
**09 · Exclusive Securities-Lending Mandate Bid Valuation** (A — Securities finance; US and European fund lending; priority 89/100)

Problem: A guaranteed exclusivity payment can exceed uncertain feasible lending profit. Decision/value: Estimate risk-adjusted maximum bid for a defined exclusive mandate. H1: Downside-aware bid rules reduce loss-making mandates 10% at comparable participation.

Formulation: max_b p_win(b)·(E[R−K−b | win,b]−λES_95(b+K−R | win,b)); R/K/b=USD revenue, operating cost, guaranteed bid; p_win is bounded award probability estimated only from approved bid outcomes, not assumed known. Include no-bid with value zero; owner restrictions hard constraints; 0≤b≤risk budget. If competition is unidentified, report break-even bid bounds rather than an optimal bid.

Data/time: public fund reports, mandate terms, historical loan opportunity and revenue, guarantee/fees; bid clock prior to award. Baseline: trailing average revenue less flat buffer. Candidate: hierarchical cash-flow simulation. Advanced: distributionally robust bid cap under demand and recall shocks. Gate: ≥10% reduction in loss-making simulated awards; participation within 5pp. Risk: selection of won mandates and unknown competing bids. Difficulty/feasibility: high/medium. Publication direction: Risk-adjusted valuation of exclusive lending franchise. Novelty: Not owner fee-share mechanism: upfront guarantee/auction bid and downside.

Hypothetical 24-month total project expenditure $145k (engineering, data, maintenance); annual incremental benefit $100k net of direct implementation/execution frictions; launch delay 8 months. Driver: 20 prospective mandates × $5k annual net avoided overbid. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=-8.0%; at half benefit -54.0%; at zero benefit −100%; annual break-even $108.8k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.

Sources: [SEC N-PORT data](https://www.sec.gov/data-research/sec-markets-data/form-n-port-data-sets); [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces). Licensed: historical aggregate lending fee and demand benchmarks. Permissioned: approved historical bids and mandate terms. Tools (proposed): pymc,numpy,scipy.

## 10 — Sponsored Repo Contingent Guaranty Cost Allocation
**10 · Sponsored Repo Contingent Guaranty Cost Allocation** (A — Securities finance; US centrally cleared Treasury repo; priority 88/100)

Problem: Sponsor obligations can generate contingent costs absent from ordinary client financing fees. Decision/value: Estimate attributable contingent guarantee cost for pricing, not legal exposure recognition. H1: Scenario-based charge reduces stress-cost forecast error 10% relative to flat notional surcharge.

Formulation: K_i=E[L(S)−L(S\i)]+λ[ES(L(S))−ES(L(S\i))]; S=portfolio, L=USD contractual sponsor loss; charge attribution separately reconcile total, only approved scope.

Data/time: sponsor agreement, member rules, positions, stress loss and approved resource costs; decision before pricing from then-current terms. Baseline: flat basis-point surcharge. Candidate: marginal scenario expected loss. Advanced: cooperative-game allocation of nonlinear contingent liquidity cost. Gate: ≥10% lower heldout stress cost MAE; reconciled portfolio charge within 1%. Risk: rare stress and rule interpretation; no assumed guarantee scope. Difficulty/feasibility: high/medium. Publication direction: Contingent sponsorship economics. Novelty: Different from initial margin/default fund attribution: sponsor-specific contractual contingent cost.

Hypothetical 24-month total project expenditure $160k (engineering, data, maintenance); annual incremental benefit $100k net of direct implementation/execution frictions; launch delay 8 months. Driver: $500m average eligible client financing × 2 bp annual net. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=-16.7%; at half benefit -58.3%; at zero benefit −100%; annual break-even $120.0k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.

Sources: [DTCC Sponsored Service](https://www.dtcc.com/products-and-services/clearing-settlement-services/fixed-income-clearing-corporation-ficc/government-securities-division-gsd/sponsored-service). Licensed: approved clearing rule and market cost history. Permissioned: authorized sponsor agreements and stress exposures. Tools (proposed): numpy,scipy,cvxpy.

## 11 — Supplier-Finance Adjusted Working-Capital Quality
**11 · Supplier-Finance Adjusted Working-Capital Quality** (B — Domestic/global quant; US equities and credit; priority 97/100)

Problem: Reported payable days can rise because suppliers are financed through intermediaries, not operating efficiency. Decision/value: Flag cash conversion improvement that depends on supplier finance. H1: Obligation-adjusted payable measures improve next-year cash-flow downside Brier score 10%.

Formulation: AP*=AP−S where S=disclosed supplier-finance obligations included in AP; DPO*=365 AP*/COGS; classify unknown overlap as interval; USD units; COGS>0.

Data/time: filings/accession, AP, COGS, disclosed obligations and classification, cash flows; first dissemination then next session. Baseline: reported DPO and cash flow trend. Candidate: evidence-backed adjustment with logistic panel. Advanced: partial identification and survival model for financing unwind. Gate: ≥10% lower Brier; ≥98% extraction precision on adjudicated spans. Risk: disclosure classification and accounting overlap; do not subtract unknown balances. Difficulty/feasibility: medium/high public prototype. Publication direction: Working capital measurement and disclosure NLP. Novelty: Not XBRL cash conversion reversal: specifically supplier-finance classification and unwind.

Hypothetical 24-month total project expenditure $115k (engineering, data, maintenance); annual incremental benefit $126k net of direct implementation/execution frictions; launch delay 4 months. Driver: 700 analyst reviews × $180 net saved/year. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=+82.6%; at half benefit -8.7%; at zero benefit −100%; annual break-even $69.0k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.

Sources: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces). Licensed: point-in-time equity/credit histories. Permissioned: approved analyst labels and cost model. Tools (proposed): duckdb,polars,statsmodels,pydantic.

## 12 — Indonesia Nickel Intermediate-to-Class-1 Conversion Bottleneck
**12 · Indonesia Nickel Intermediate-to-Class-1 Conversion Bottleneck** (B — Domestic/global quant; Indonesia/global metals; priority 96/100)

Problem: Total nickel tonnage masks product-grade conversion constraints and deliverable supply. Decision/value: Estimate grade-specific scarcity and producer margin sensitivity. H1: Conversion-capacity-adjusted supply improves quarterly nickel spread or margin MAE 10%.

Formulation: Q1≤min(K,ηQ_int); Q1=class-1 equivalent tonnes, K=qualified conversion capacity tonnes, η=recovery; mass balance by product; spread forecast conditional on Q1.

Data/time: annual USGS production vintage, project start/ramp announcements, grade inventory, spreads; after actual release only. Baseline: total mined nickel growth. Candidate: physical flow balance with constrained conversion. Advanced: network flow with uncertain ramp and substitution elasticity. Gate: ≥10% lower holdout spread or margin MAE; mass-balance error≤1%. Risk: grade definitions and capacity ramp actuals unavailable; no immediate supply assumption. Difficulty/feasibility: high/medium. Publication direction: Physical grade constraints in commodity pricing. Novelty: Not off-warrant metals inventory or PGM demand: nickel conversion supply.

Hypothetical 24-month total project expenditure $150k (engineering, data, maintenance); annual incremental benefit $100k net of direct implementation/execution frictions; launch delay 7 months. Driver: $40m eligible scenario exposure × 25 bp annual net. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=-5.6%; at half benefit -52.8%; at zero benefit −100%; annual break-even $105.9k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.

Sources: [USGS Indonesia mineral information](https://www.usgs.gov/centers/national-minerals-information-center/indonesia). Licensed: grade-specific prices, exchange inventory and project dataset. Permissioned: approved producer exposure weights. Tools (proposed): scipy,cvxpy,pymc.

## 13 — Spain Hotel Occupancy–Room-Rate Mix Earnings Nowcast
**13 · Spain Hotel Occupancy–Room-Rate Mix Earnings Nowcast** (B — Domestic/global quant; Spain and European hotel equities; priority 95/100)

Problem: Aggregate tourism growth confounds occupancy, room price and changing hotel category mix. Decision/value: Estimate local operating revenue and earnings sensitivity from fixed-mix hotel data. H1: Fixed-mix occupancy and ADR components improve quarterly revenue forecast MAE 10% over tourist-night growth.

Formulation: RevPAR=ADR×O; fixed weights w_r,c sum to 1; R*=Σw ADR·O; ADR=EUR/occupied room, O=room occupancy fraction (not bed occupancy); reconcile compatible series.

Data/time: INE regional/category ADR, room occupancy/RevPAR, issuer location mix, financials; use vintage published monthly after release. Baseline: national overnight stay growth. Candidate: fixed-weight decomposition and distributed lag panel. Advanced: hierarchical region/category state-space with capacity changes. Gate: ≥10% lower revenue MAE; reconcile reported RevPAR where comparable. Risk: bed occupancy not room occupancy; changing portfolio mix. Difficulty/feasibility: medium/high for public monitoring. Publication direction: Tourism price/quantity aggregation and earnings. Novelty: Distinct from airline rail substitution or shipping: hotel room economics.

Hypothetical 24-month total project expenditure $105k (engineering, data, maintenance); annual incremental benefit $90k net of direct implementation/execution frictions; launch delay 4 months. Driver: 500 research hours × $180 net annually. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=+42.9%; at half benefit -28.6%; at zero benefit −100%; annual break-even $63.0k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.

Sources: [INE hotel survey](https://www.ine.es/dyngs/INEbase/en/operacion.htm?c=Estadistica_C&cid=1254736177015&idp=1254735576863&menu=ultiDatos); [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces). Licensed: historical listed hotel prices and geographic portfolio data. Permissioned: approved exposure/earnings labels. Tools (proposed): polars,statsmodels,pymc.

## 14 — Euro Sovereign Greenium Liquidity-Matched Twin Curve
**14 · Euro Sovereign Greenium Liquidity-Matched Twin Curve** (B — Domestic/global quant; Germany/France euro rates; priority 94/100)

Problem: Observed green bond spreads conflate green preference with coupon, duration and liquidity. Decision/value: Evaluate relative-value hedge only after matching conventional sovereign twins. H1: Liquidity-adjusted twin model reduces heldout spread forecast RMSE 10% versus raw yield gap.

Formulation: g=y_green−Σw_j y_j; yields bp, w≥0,sum w=1, matched DV01/key-rate exposures within tolerance; hedge costs and bid/ask included.

Data/time: bond issuance terms, point-in-time quotes and sizes, liquidity, matched universe; decision after synchronized executable quotes. Baseline: nearest-maturity conventional bond yield difference. Candidate: duration/key-rate constrained matching regression. Advanced: state-space liquidity and clientele decomposition. Gate: ≥10% lower holdout RMSE and positive after-cost paper value before execution. Risk: selection and liquidity confounding; greenium not causal without identification. Difficulty/feasibility: medium-high/medium. Publication direction: Matched sovereign environmental-label pricing; builds on Banque de France study. Novelty: Distinct from sovereign curve shock, carbon futures or bank funding spread.

Hypothetical 24-month total project expenditure $140k (engineering, data, maintenance); annual incremental benefit $100k net of direct implementation/execution frictions; launch delay 6 months. Driver: $50m eligible hedged exposure × 20 bp annual net. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=+7.1%; at half benefit -46.4%; at zero benefit −100%; annual break-even $93.3k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.

Sources: [Banque de France working paper on greenium](https://www.banque-france.fr/en/publications-and-statistics/publications/pricing-green-bonds-greenium-dynamics-and-role-retail-investors). Licensed: licensed sovereign green/conventional executable quotes and reference data. Permissioned: approved risk and hedge-cost inputs. Tools (proposed): scipy,cvxpy,statsmodels.

## 15 — Mutual Fund Capital-Gain Distribution Tax Drag Nowcast
**15 · Mutual Fund Capital-Gain Distribution Tax Drag Nowcast** (B — Domestic/global quant; US taxable fund allocation; priority 93/100)

Problem: Investors may underestimate taxable fund distributions ahead of portfolio selection. Decision/value: Estimate distribution risk before taxable allocations; no personalized tax advice. H1: Preannounced distribution and realized-gain features improve distribution-size MAE 10% over historical yield.

Formulation: D_i=G_i/N_i; G=USD distributable realized gains after applicable offsets, N=shares; estimated tax drag τD/P with assumed tax rate τ and NAV P; uncertainty if tax basis unknown.

Data/time: fund filings, announced estimates and dates, distribution outcomes, NAV, turnover; use only public announcements available before allocation. Baseline: prior-year distribution yield. Candidate: hierarchical two-part distribution-size model. Advanced: interval forecast with flows and embedded gains uncertainty. Gate: ≥10% lower MAE and calibrated 80% interval coverage; no leakage. Risk: holdings market value not tax basis; tax treatment varies. Difficulty/feasibility: medium/high for public estimates. Publication direction: Fund distribution forecasting and after-tax implementation. Novelty: Different from prior wash-sale optimization: fund-level distributed gain uncertainty.

Hypothetical 24-month total project expenditure $110k (engineering, data, maintenance); annual incremental benefit $90k net of direct implementation/execution frictions; launch delay 5 months. Driver: $60m hypothetical eligible assets × 15 bp annual avoidable tax drag. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=+29.5%; at half benefit -35.2%; at zero benefit −100%; annual break-even $69.5k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.

Sources: [SEC N-PORT data](https://www.sec.gov/data-research/sec-markets-data/form-n-port-data-sets); [IRS Publication 550](https://www.irs.gov/publications/p550); [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces). Licensed: historical distributions, fund NAV and survivorship-free universe. Permissioned: approved hypothetical tax scenarios. Tools (proposed): polars,statsmodels,pymc.

## 16 — Index Dispersion Hedge under Correlation-Skew Asymmetry
**16 · Index Dispersion Hedge under Correlation-Skew Asymmetry** (B — Domestic/global quant; US equity index options; priority 92/100)

Problem: ATM implied correlation can understate asymmetric downside co-movement and dispersion hedge risk. Decision/value: Choose bounded dispersion hedge given correlation-skew and executable option costs. H1: Skew-aware hedge reduces heldout downside hedge ES 10% at equal carry budget.

Formulation: ρ=(σ_I²−Σw_i²σ_i²)/(2Σ_{i<j}w_iw_jσ_iσ_j); implied vols annualized, weights fixed as-of; enforce feasible covariance PSD, vega and gamma limits; compare strike slices consistently.

Data/time: index and constituent option bid/ask, weights, realized returns, strike/tenor, corporate actions; synchronized quotes before hedge. Baseline: ATM correlation hedge with constant weights. Candidate: skew-slice correlation stress and constrained hedge. Advanced: PSD scenario covariance and robust vega allocation. Gate: ≥10% lower 95% ES with carry within 5%; no arbitrage violations. Risk: index and component skew mismatch, quote depth, historical membership. Difficulty/feasibility: high/medium. Publication direction: Asymmetric correlation hedge and dispersion implementation. Novelty: Not volatility surface repair or covariance break controller: cross-sectional option-implied downside correlation.

Hypothetical 24-month total project expenditure $165k (engineering, data, maintenance); annual incremental benefit $90k net of direct implementation/execution frictions; launch delay 8 months. Driver: $30m hypothetical risk capital × 30 bp annual net. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=-27.3%; at half benefit -63.6%; at zero benefit −100%; annual break-even $123.8k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.

Sources: [Cboe implied correlation](https://www.cboe.com/us/indices/implied). Licensed: licensed full historical options chains, constituent weights and depth. Permissioned: approved paper hedge costs and risk limits. Tools (proposed): numpy,scipy,cvxpy.

## 17 — Thai Tourism Forward Bookings and Baht Receipt Risk
**17 · Thai Tourism Forward Bookings and Baht Receipt Risk** (B — Domestic/global quant; Thailand EM FX; priority 91/100)

Problem: Visitor arrivals are backward-looking; advance bookings may predict service-export cash receipts. Decision/value: Assess next-quarter THB risk using booking signal rather than total arrivals alone. H1: Advance bookings improve next-quarter tourism-receipts nowcast RMSE 10% and FX risk calibration relative to arrivals-only baseline.

Formulation: R_{t+h}=Σ_r N_{r,t+h} s_{r,t+h}; R=THB receipts, N=visitor stays, s=THB per stay; regional booking rates predict N subject to capacity; FX hedge evaluated separately.

Data/time: BOT booking/occupancy release, arrivals, receipts, FX and tourism season; first release timestamp, quarter ahead target. Baseline: seasonal arrivals and FX history. Candidate: mixed-frequency distributed lag. Advanced: hierarchical regional booking state-space and quantile FX model. Gate: ≥10% receipts RMSE reduction; FX Brier noninferior. Risk: bookings not realized stays; receipt data release vintages needed. Difficulty/feasibility: medium/high public nowcast, conditional FX. Publication direction: Leading services export and EM FX risk. Novelty: Distinct from Philippines remittance origin and Spain hotel: booking-led external receipt channel.

Hypothetical 24-month total project expenditure $125k (engineering, data, maintenance); annual incremental benefit $80k net of direct implementation/execution frictions; launch delay 5 months. Driver: $40m eligible FX hedge × 20 bp annual net. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=+1.3%; at half benefit -49.3%; at zero benefit −100%; annual break-even $78.9k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.

Sources: [Bank of Thailand tourism indicators](https://app.bot.or.th/BTWS_STAT/statistics/ReportPage.aspx?language=eng&reportID=875). Licensed: historical FX executable data and tourism receipt vintages. Permissioned: approved exposure and hedge costs. Tools (proposed): statsmodels,polars,pymc.

## 18 — Coffee Crop-Year Revision and Calendar Carry
**18 · Coffee Crop-Year Revision and Calendar Carry** (B — Domestic/global quant; Brazil/Vietnam/global coffee; priority 90/100)

Problem: Crop estimates are revised at irregular intervals and marketed supply may differ from calendar-year totals. Decision/value: Test whether first-release crop revisions improve spread risk forecasts. H1: Vintage crop balance innovations reduce next-month calendar-spread forecast MAE 10%.

Formulation: Z=(Q_rev−Q_prev)/Use_prev; Q=tonnes crop-year production, Use=tonnes prior known usage; S=F_near−F_far USD/unit; constrain contract grade/currency and no roll leakage.

Data/time: USDA report prior and current released vintages, crop year, export and inventory, futures quotes; December 16 release unavailable today; use actual release clock. Baseline: seasonal spread and lagged inventories. Candidate: release-event local projections. Advanced: state-space marketed supply with crop-year scenarios. Gate: ≥10% lower holdout MAE; positive after-cost paper economics required for trading. Risk: Brazil/Vietnam grades differ, two reports/year limits effective n. Difficulty/feasibility: medium-high/medium; sample size gate. Publication direction: Vintage commodity balance and calendar spreads. Novelty: Not wheat inspections or weather-energy: crop-year coffee forecast revisions.

Hypothetical 24-month total project expenditure $135k (engineering, data, maintenance); annual incremental benefit $75k net of direct implementation/execution frictions; launch delay 7 months. Driver: $25m hypothetical hedge × 30 bp annual net. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=-21.3%; at half benefit -60.6%; at zero benefit −100%; annual break-even $95.3k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.

Sources: [USDA FAS coffee report announcement](https://fas-prod.azureedge.us/report-release-announcement/coffee-world-markets-and-trade-11). Licensed: licensed grade-specific futures curves and physical data. Permissioned: approved cost and risk scenarios. Tools (proposed): statsmodels,numpy,polars.

## 19 — US Hospital Reimbursement Exposure and Credit Margins
**19 · US Hospital Reimbursement Exposure and Credit Margins** (B — Domestic/global quant; US healthcare credit/equities; priority 89/100)

Problem: System-level financials hide variation in Medicare outpatient exposure across hospitals. Decision/value: Map reimbursement sensitivity to issuer downside and bond watchlists. H1: Facility-weighted exposure improves next-year issuer operating margin MAE 10% versus consolidated payer mix.

Formulation: ΔM_i≈Σ_h w_ih s_h Δp_h; w=issuer revenue share, s=eligible outpatient reimbursement share, Δp=approved effective fractional rate change; no double counting facilities.

Data/time: CMS cost report publication, facility-to-issuer history, rule effective dates and releases, financials; freeze exposure prior to rule announcement. Baseline: consolidated payer mix and trailing margin. Candidate: facility exposure panel and scenario regression. Advanced: hierarchical measurement-error panel with ownership changes. Gate: ≥10% margin MAE improvement; ≥98% mapping precision. Risk: CMS annual reports lag, payment mix and case severity; actual rule tables unverified. Difficulty/feasibility: medium-high/high for public prototype. Publication direction: Facility-to-issuer regulated price transmission. Novelty: Unlike Taiwan electricity tariff or healthcare FDA events: hospital payment policy exposure.

Hypothetical 24-month total project expenditure $130k (engineering, data, maintenance); annual incremental benefit $90k net of direct implementation/execution frictions; launch delay 6 months. Driver: 600 research reviews × $150 annual net. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=+3.8%; at half benefit -48.1%; at zero benefit −100%; annual break-even $86.7k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.

Sources: [CMS hospital cost reports](https://data.cms.gov/provider-compliance/cost-reports/hospital-provider-cost-report); [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces). Licensed: licensed issuer credit pricing and facility ownership history. Permissioned: approved risk mapping and outcome labels. Tools (proposed): duckdb,polars,statsmodels.

## 20 — Canadian Lumber Producer Price Pass-Through to US Builders
**20 · Canadian Lumber Producer Price Pass-Through to US Builders** (B — Domestic/global quant; Canada/US equities and lumber; priority 88/100)

Problem: Producer prices, US construction demand and builders' actual contracted input costs can diverge. Decision/value: Estimate lagged input price pass-through and hedge budget for builders. H1: Lagged price and exposure model improves quarterly gross margin MAE 10% over spot lumber-only benchmark.

Formulation: ΔGM_i=α_i+Σ_l β_l e_i Δlog(P_{t-l}·FX_{t-l})+γX; P=CAD index proxy, FX=USD/CAD, e=predetermined input exposure; fixed index units, β calibrated; no presumed hedge access.

Data/time: StatCan monthly IPPI vintages, US builder filings/contract inputs, FX and lumber quotes; decision after release and before earnings. Baseline: spot lumber price change and prior margin. Candidate: distributed lag with firm exposure. Advanced: partial identification of contract pass-through and regime change. Gate: ≥10% margin MAE improvement with holdout issuer coverage≥70%. Risk: index broad product mix, tariffs and contract timing confound causality. Difficulty/feasibility: medium/high monitoring. Publication direction: Cross-border input price pass-through and margins. Novelty: Not nearshoring or fertilizer input economics: bilateral lumber price/contract lags.

Hypothetical 24-month total project expenditure $120k (engineering, data, maintenance); annual incremental benefit $60k net of direct implementation/execution frictions; launch delay 6 months. Driver: $40m scenario exposure × 15 bp annual net. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=-25.0%; at half benefit -62.5%; at zero benefit −100%; annual break-even $80.0k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.

Sources: [Statistics Canada IPPI table](https://www150.statcan.gc.ca/t1/tbl1/en/tv.action?pid=1810026601); [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces). Licensed: licensed lumber futures, builder estimates and historical prices. Permissioned: approved portfolio exposure weights and hedge costs. Tools (proposed): polars,statsmodels,pymc.
