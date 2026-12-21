# 08 — Locate Request Expiry Censoring and Latent Demand Lifetime

**A — Securities finance | US stock loan | Priority 90/100 | Proposal only**

## Testable economics
Automated expiry is not proof that borrow demand vanished; treating it as cancellation distorts staffing and reservation decisions.
H1: Competing-risk model reduces 60-minute active-demand Brier score by 10% versus expiry-as-cancel, verified against independent follow-up labels.
H0: candidate does not achieve preregistered improvement subject to hard constraints.
T=min(T_fill,T_cancel,T_admin). Model cause-specific hazard lambda_k(t|X)=lambda_0k(t)exp(beta_k X) for fill/cancel; administrative expiry is right censoring only if conditional independence holds, otherwise sensitivity bounds. Active S(t)=exp(-int(sum_k lambda_k)du). Reserve <= authorized inventory.
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $130k; launch month 6; annual net operating benefit $100k, assumption 2,000 avoidable misreservations × $50 net annual value. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = +15.4%; 50% realization -42.3%; zero benefit −100%; break-even annual benefit $86.7k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.

## Requirements and acceptance
REQ-01: Validate request_id, open_at, explicit_cancel_at, fill_at, administrative_expiry_at, followup_label, requested_qty and rights before calculation. AC-01: reject missing required fields/unknown units or release clock.
REQ-02: Implement Treat expiry as cancellation and Competing-risk survival with censored requests on matched decision sets. AC-02: Competing-risk model reduces 60-minute active-demand Brier score by 10% versus expiry-as-cancel, verified against independent follow-up labels.
REQ-03: Preserve hard constraints from formulation and report abstentions. AC-03: zero seeded illegal/invalid decisions, test Expiry followed by fill, duplicate request, informative expiry.
NFR-01: deterministic reproducible manifest with code/config/data hashes; no unapproved raw data export. AC-04: repeated fixed-seed run produces identical outputs within declared numerical tolerance.
Domain fields: request_id, open_at, explicit_cancel_at, fill_at, administrative_expiry_at, followup_label, requested_qty. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Risks: Expiry followed by fill, duplicate request, informative expiry; selection and survivorship bias from incomplete populations; no causal or tradable claim without identification and executable costs.
