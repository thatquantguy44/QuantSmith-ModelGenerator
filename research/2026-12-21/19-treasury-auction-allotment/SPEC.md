# 19 — Treasury Auction Bidder-Allotment Surprise and Curve Hedge

**B — Domestic/global quant | US rates | Priority 89/100 | Proposal only**

## Testable economics
Bid-to-cover can obscure shifts across bidder classifications; reported allocations may not identify ultimate owners.
H1: Composition surprise improves next-session duration-neutral curve shock RMSE by 10% over auction tail and bid-to-cover alone.
H0: candidate does not achieve preregistered improvement subject to hard constraints.
Let w_k=A_k/sum_j A_j for mutually exclusive competitive allotments; z=w-E_train[w|tenor,size,calendar]; regress delta y_hedged=beta'z+gamma tail+epsilon. Enforce sum w=1, hedge weights satisfy DV01 neutrality and position bounds. Bidder categories are not investor nationality.
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $125k; launch month 6; annual net operating benefit $90k, assumption $450m hypothetical eligible hedge exposure × 2 bp annual net value. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = +8.0%; 50% realization -46.0%; zero benefit −100%; break-even annual benefit $83.3k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.

## Requirements and acceptance
REQ-01: Validate auction_id, tenor, offering, competitive category accepted amounts, result time, when-issued price, curve quotes and rights before calculation. AC-01: reject missing required fields/unknown units or release clock.
REQ-02: Implement Tail, bid-to-cover and lagged curve and Composition residual ridge/local projection on matched decision sets. AC-02: Composition surprise improves next-session duration-neutral curve shock RMSE by 10% over auction tail and bid-to-cover alone.
REQ-03: Preserve hard constraints from formulation and report abstentions. AC-03: zero seeded illegal/invalid decisions, test Noncompetitive included in denominator, classification changes, result timestamp leak.
NFR-01: deterministic reproducible manifest with code/config/data hashes; no unapproved raw data export. AC-04: repeated fixed-seed run produces identical outputs within declared numerical tolerance.
Domain fields: auction_id, tenor, offering, competitive category accepted amounts, result time, when-issued price, curve quotes. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Risks: Noncompetitive included in denominator, classification changes, result timestamp leak; selection and survivorship bias from incomplete populations; no causal or tradable claim without identification and executable costs.
