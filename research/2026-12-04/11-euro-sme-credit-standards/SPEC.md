# SPEC — Euro-Area Bank Lending Standards and SME Equity Credit Sensitivity
QMG-20261204-11 | B — Domestic/global quant | Germany, France, Italy, Spain; European equities and credit | Draft v0.1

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

## Requirements / acceptance
- REQ-01: schema at issuer × country × quarterly release vintage; AC-01: reject unavailable/revised-forward observations and unit mismatches.
- REQ-02: implement Country and sector macro logistic model; AC-02: reconcile synthetic baseline and decision costs, with matched feasible opportunities.
- REQ-03: implement Hierarchical panel logit with credit supply/demand separation; AC-03: reproduce frozen holdout and meet gate: 10% Brier improvement and stable effect across held-out countries; report associations if causal assumptions fail.
- REQ-04: emit Brier score, calibration, earnings risk, net risk-adjusted overlay; AC-04: quantify uncertainty, capacity and negative scenarios, not only means.
- NFR-01: deterministic replay with config/data hashes; AC-05: repeat identical synthetic run, check Lead BLS placebo, low-bank-dependence negative control, country holdout.
- NFR-02: fail closed on unauthorized rights/data and action; AC-06: no restricted data in artifacts and no unapproved actions.

Non-goals: live orders, legal certification, empirical claims from public proxies, or automated production approval.
