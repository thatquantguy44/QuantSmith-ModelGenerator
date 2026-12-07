# SPEC — A08 — Prospective Loan Transparency and Fee Dispersion Study
Status: proposed; US equity securities lending.
## Decision and falsification
Dissemination may change price dispersion and participation, but the proposed public regime is not yet available. H1: After verified dissemination, matched-security fee dispersion falls at least 10% relative to unaffected controls without lower eligible participation. H0: candidate fails the preregistered gate against credible baseline. BLOCKED empirical until actual release and ≥6 months comparable pre/post history; then ≥10% decline and noninferior participation
## Model
log(IQRfee_i,t+ε)=α_i+δ_t+β Treat_i×Post_t+γX_i,t; β ≤ log(0.9), IQR fee bps for comparable terms; participation secondary. Require stable pre-trends and common support.
## Contract
rule scope, actual dissemination timestamp, fee observations, term, security, volume and eligible participants. Freeze eligibility and outcome definition before actual event; public dissemination deferred beyond 24-month horizon under verified order; no pre-event results claimed. Record source ID, observation/effective, published, available_at, ingestion and immutable revision. No later record in earlier decision. Missing permissions or material inputs block.
## Traceability
REQ-01 represent domain state and constraints; AC-01 exact synthetic state reconstruction including placebo date, rule scope revision, no public feed, delayed publication.
REQ-02 implement baseline Matched pre-event fee-dispersion panel; AC-02 verify matched opportunity set and complete costs.
REQ-03 implement Prospective difference-in-differences with event-time effects; AC-03 evaluate dispersion ratio, pre-trend test, coverage, participation against gate BLOCKED empirical until actual release and ≥6 months comparable pre/post history; then ≥10% decline and noninferior participation.
REQ-04 produce source-linked uncertainty and capacity report; AC-04 document Only pilot design and data readiness inside 24 months; no trading/fee uplift credited. and sensitivity to Policy timing may change; spillovers and vendor coverage changes invalidate controls..
NFR-01 deterministic run ID/seed, version hashes and negative fixtures; NFR-02 no private disclosure or automatic actions; AC-05 reject future/unauthorized inputs, exact replay and independent review.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $90k (development, data and maintenance); launch after 24 months; annual operating benefit net of direct incremental execution costs $0k, assumed from $0 operating benefit before confirmed dissemination; design expense only. Gross 24-month benefit $0.0k; net ROI -100.0% = (benefit−cost)/cost. At 50% benefit realization ROI -100.0%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit not achievable within horizon.
## Non-goals
No live action, legal certification, proven P&L or completed test. Policy timing may change; spillovers and vendor coverage changes invalidate controls.
