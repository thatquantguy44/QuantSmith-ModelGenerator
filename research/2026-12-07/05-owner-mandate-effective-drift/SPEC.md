# SPEC — A05 — Beneficial-Owner Lending Mandate Effective-Date Drift
Status: proposed; Global agent securities lending.
## Decision and falsification
Signed mandate amendments may change whether already-open or new loans remain permitted, and operations may apply the wrong version. H1: Event-sourced authorization replay catches all seeded grandfathering/expiry violations and reduces manual false flags by 25%. H0: candidate fails the preregistered gate against credible baseline. 100% seeded unauthorized cases detected; ≥25% fewer false flags; every decision cites rule version
## Model
A(l,t)=AND_k r_k(l,version(t),status_l); r_k Boolean signed mandate rule, A authorization; unknown→review, not permit. Existing loans distinguish grandfathered vs immediate prohibition; no automatic recalls.
## Contract
mandate version, signed/received/effective timestamps, rule scope, grandfather flag, loan origination and status. Evaluate at origination and every effective rule transition using only received signed versions; future effective amendments are not retroactive. Record source ID, observation/effective, published, available_at, ingestion and immutable revision. No later record in earlier decision. Missing permissions or material inputs block.
## Traceability
REQ-01 represent domain state and constraints; AC-01 exact synthetic state reconstruction including future-dated restriction with grandfathered legacy loan; ambiguous exception.
REQ-02 implement baseline Latest mandate snapshot applied to all loans; AC-02 verify matched opportunity set and complete costs.
REQ-03 implement Bitemporal rules and transition replay; AC-03 evaluate seeded violation recall, false flags, rule provenance completeness against gate 100% seeded unauthorized cases detected; ≥25% fewer false flags; every decision cites rule version.
REQ-04 produce source-linked uncertainty and capacity report; AC-04 document Pilot synthetic mandates and read-only reports; reviewer throughput capped; counsel confirms mappings. and sensitivity to Text is not legal approval; missing grandfather clause means escalation..
NFR-01 deterministic run ID/seed, version hashes and negative fixtures; NFR-02 no private disclosure or automatic actions; AC-05 reject future/unauthorized inputs, exact replay and independent review.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $100k (development, data and maintenance); launch after 4 months; annual operating benefit net of direct incremental execution costs $105k, assumed from 500 review hours × $150 plus $30k annual rework reduction. Gross 24-month benefit $175.0k; net ROI +75.0% = (benefit−cost)/cost. At 50% benefit realization ROI -12.5%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $60.0k.
## Non-goals
No live action, legal certification, proven P&L or completed test. Text is not legal approval; missing grandfather clause means escalation.
