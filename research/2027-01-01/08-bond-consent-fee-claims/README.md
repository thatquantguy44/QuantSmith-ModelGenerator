# README — Loaned bond consent-fee entitlement reconciliation
A — Securities finance | US corporate bond lending | 08 | DESIGN ONLY — implementation/empirical validation BLOCKED.

Category: A — Securities finance; US corporate bond lending; score 94/100.

Problem/decision: Consent solicitations can create conditional fees payable only when eligibility and valid consent are established; a loan position alone is insufficient.

Hypothesis/go threshold: 100% seeded unauthorized claims rejected; 25% fewer false entitlement breaks. Null: no material improvement over feasible baseline or any hard constraint violation.

Mathematics: E_i=q_i a_i f_i J_i−d_i; q eligible face amount, a fee per unit convention, f FX if needed, J confirmed contractual/consent condition, d confirmed payment; ambiguous J yields interval not payable assertion.

Baseline: Position × announced fee. Candidate: Evidence-linked conditional claim ledger. Advanced: Three-valued logic verifier for amendments, deadlines and revocations.

Input contract: bond_id, solicitation_version, record_date, consent_deadline, eligible_face, fee_basis, confirmed_consent_at, cash_received. Timing: At entitlement review use contemporaneous solicitation and authorized consent status; later payments only labels. Leakage/survivorship risks: Assuming lender receives issuer fee automatically; revoked consent; post-deadline amendments.

1. Public first: EDGAR issuer filing search for publicly disclosed solicitations; no guarantee complete coverage. Verified source pages (not datasets downloaded):
- https://www.sec.gov/search-filings/edgar-application-programming-interfaces
2. Licensed: licensed corporate-action notifications and bond terms. Obtain written research and retention rights; no redistribution.
3. Permissioned: permissioned loan agreement, owner authorization, consent confirmations. No actual records or identifiers in public repo. Verify granular availability, historical vintages and licensing before use.

Illustrative, undiscounted 24-month project ROI only: budget $105k (development/data/maintenance), annual net benefit $100k after direct execution friction, launch delay 4 months, driver 800 avoided reviews × $125. ROI=(B*(24-d)/12-C)/C=58.7%; at 50% benefit -20.6%; zero benefit −100%; annual break-even $63.0k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.

Feasibility: Medium difficulty; synthetic prototype feasible. Publication contribution: Contract-contingent entitlement verification. Novelty screen: Unlike tender fulfillment or spin-off ledger: contingent bond consent consideration.

