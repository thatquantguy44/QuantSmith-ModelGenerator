# SPEC — Loaned bond consent-fee entitlement reconciliation
A — Securities finance | US corporate bond lending | 08 | DESIGN ONLY — implementation/empirical validation BLOCKED.

## REQ-08-01 decision and falsifiable hypothesis
Consent solicitations can create conditional fees payable only when eligibility and valid consent are established; a loan position alone is insufficient.
H1: 100% seeded unauthorized claims rejected; 25% fewer false entitlement breaks. H0: not materially improved or unsafe.
## REQ-08-02 mathematical contract
E_i=q_i a_i f_i J_i−d_i; q eligible face amount, a fee per unit convention, f FX if needed, J confirmed contractual/consent condition, d confirmed payment; ambiguous J yields interval not payable assertion.
## REQ-08-03 data
bond_id, solicitation_version, record_date, consent_deadline, eligible_face, fee_basis, confirmed_consent_at, cash_received. At entitlement review use contemporaneous solicitation and authorized consent status; later payments only labels
## NFR-08-01 temporal and rights
Every record carries observed_at, published_at, ingested_at, available_at=max(publication/authorized receipt, ingestion delay), source_version, source_hash, rights_class and UTC decision_time. Enforce available_at <= decision_time; unknown publication time => quarantine or conservative next-session availability, never observation-date substitution. Train transforms on training rows only; preserve expired/delisted/terminated instruments and revision versions.
NFR-08-02: deterministic seeded replay and reproducible environment; 100% hard-constraint checks; log p95/p99 and peak memory without pretending targets measured.
## AC-08-01 baseline and acceptance
Position × announced fee → Evidence-linked conditional claim ledger → Three-valued logic verifier for amendments, deadlines and revocations. 100% seeded unauthorized claims rejected; 25% fewer false entitlement breaks.
Risks: Assuming lender receives issuer fee automatically; revoked consent; post-deadline amendments. Illustrative, undiscounted 24-month project ROI only: budget $105k (development/data/maintenance), annual net benefit $100k after direct execution friction, launch delay 4 months, driver 800 avoided reviews × $125. ROI=(B*(24-d)/12-C)/C=58.7%; at 50% benefit -20.6%; zero benefit −100%; annual break-even $63.0k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.
