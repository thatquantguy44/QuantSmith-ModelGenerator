# 18 — American Option Dividend Assignment Liquidity Risk

**B — Domestic/global quant | US equity options | Priority 90/100 | Proposal only**

## Testable economics
Short option exposure may turn into a stock and cash obligation before expiry; moneyness alone misses dividend incentives and allocation uncertainty.
H1: Dividend-aware exercise hazard cuts unexpected assignment cash-flow RMSE by 10% at fixed hedge carry versus moneyness rule.
H0: candidate does not achieve preregistered improvement subject to hard constraints.
For call, exercise advantage A=(S-K)^+-C_cont where C_cont from dividend-aware tree; estimate p=logit^{-1}(beta0+beta1 A+beta2 days_to_ex). For short n contracts multiplier m, assigned Q=m Binomial(n,p) is initial approximation; cash/stock obligations by side; optimize liquidity buffer under ES constraint, allow clustered assignment.
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $145k; launch month 7; annual net operating benefit $100k, assumption $500m hypothetical option-related liquidity exposure × 2 bp net annual value. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = -2.3%; 50% realization -51.1%; zero benefit −100%; break-even annual benefit $102.4k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.

## Requirements and acceptance
REQ-01: Validate contract_id, style, strike, expiry, multiplier, spot, dividend announcement/version, executable quote, exercise/assignment outcome and rights before calculation. AC-01: reject missing required fields/unknown units or release clock.
REQ-02: Implement ITM and days-to-expiry threshold and Dividend-adjusted tree plus calibrated hazard on matched decision sets. AC-02: Dividend-aware exercise hazard cuts unexpected assignment cash-flow RMSE by 10% at fixed hedge carry versus moneyness rule.
REQ-03: Preserve hard constraints from formulation and report abstentions. AC-03: zero seeded illegal/invalid decisions, test European exercise style, special dividend adjustment, early exercise despite OTM, correlated assignment.
NFR-01: deterministic reproducible manifest with code/config/data hashes; no unapproved raw data export. AC-04: repeated fixed-seed run produces identical outputs within declared numerical tolerance.
Domain fields: contract_id, style, strike, expiry, multiplier, spot, dividend announcement/version, executable quote, exercise/assignment outcome. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Risks: European exercise style, special dividend adjustment, early exercise despite OTM, correlated assignment; selection and survivorship bias from incomplete populations; no causal or tradable claim without identification and executable costs.
