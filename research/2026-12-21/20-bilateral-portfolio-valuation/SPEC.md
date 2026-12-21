# 20 — Bilateral Portfolio Position Valuation Residual and Flow Bounds

**B — Domestic/global quant | Global developed/emerging equity and bond allocation | Priority 88/100 | Proposal only**

## Testable economics
Changes in international portfolio positions mix valuation, currency, transactions and other adjustments; treating changes as flows misstates exposure.
H1: Valuation-aware residual improves next-report-period external equity/debt exposure forecast MAE by 10% versus raw position changes.
H0: candidate does not achieve preregistered improvement subject to hard constraints.
For bilateral position P_ab,t in reporting currency, residual F*=P_t-P_t-1(1+r_local)(1+r_fx); r are compatible asset and FX returns, not exact holdings returns. Bound F* across plausible duration/asset mixes; other adjustments remain unidentified. Aggregate only non-overlapping economy pairs.
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $130k; launch month 6; annual net operating benefit $85k, assumption $425m hypothetical monitored international exposure × 2 bp annual decision benefit. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = -1.9%; 50% realization -51.0%; zero benefit −100%; break-even annual benefit $86.7k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.

## Requirements and acceptance
REQ-01: Validate holder_economy, issuer_economy, asset_class, position, valuation_currency, release_vintage, return proxies and rights before calculation. AC-01: reject missing required fields/unknown units or release clock.
REQ-02: Implement Raw position change and lagged position and Valuation-adjusted bounded residual panel on matched decision sets. AC-02: Valuation-aware residual improves next-report-period external equity/debt exposure forecast MAE by 10% versus raw position changes.
REQ-03: Preserve hard constraints from formulation and report abstentions. AC-03: zero seeded illegal/invalid decisions, test Mirror double counting, FX sign, missing positions, offshore residence versus nationality.
NFR-01: deterministic reproducible manifest with code/config/data hashes; no unapproved raw data export. AC-04: repeated fixed-seed run produces identical outputs within declared numerical tolerance.
Domain fields: holder_economy, issuer_economy, asset_class, position, valuation_currency, release_vintage, return proxies. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Risks: Mirror double counting, FX sign, missing positions, offshore residence versus nationality; selection and survivorship bias from incomplete populations; no causal or tradable claim without identification and executable costs.
