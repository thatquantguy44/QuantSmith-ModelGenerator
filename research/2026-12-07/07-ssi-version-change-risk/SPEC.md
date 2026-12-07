# SPEC — A07 — Standing Settlement Instruction Version-Change Risk Gate
Status: proposed; US / Europe cross-border financing.
## Decision and falsification
Settlement instructions changed between trade capture and release can create mismatched or misdirected obligations. H1: Version comparison and verified-source gating catches 100% of seeded unauthorized instruction changes with 25% fewer benign escalations. H0: candidate fails the preregistered gate against credible baseline. 100% seeded unapproved changes blocked in fixtures; ≥25% fewer benign escalations; no release action
## Model
risk(x)=Σ_j w_j 1[field_j differs]+w_s 1[signature/version invalid]; approve only if trusted source, effective version, four-eyes approval and independent confirmation; risk is triage only.
## Contract
synthetic SSI key, market, account token, version, effective/received time, approval proof, settlement release status. Compare authenticated records at release time; no backdating verification; retain old and new versions. Record source ID, observation/effective, published, available_at, ingestion and immutable revision. No later record in earlier decision. Missing permissions or material inputs block.
## Traceability
REQ-01 represent domain state and constraints; AC-01 exact synthetic state reconstruction including stale authenticated instruction, duplicate change, missing second approval.
REQ-02 implement baseline Latest SSI lookup plus manual comparison; AC-02 verify matched opportunity set and complete costs.
REQ-03 implement Bitemporal field diff and approval state machine; AC-03 evaluate seeded recall, benign false escalations, review latency against gate 100% seeded unapproved changes blocked in fixtures; ≥25% fewer benign escalations; no release action.
REQ-04 produce source-linked uncertainty and capacity report; AC-04 document Synthetic tokenized SSI fixtures only; read-only 10k checks/day target; human approves. and sensitivity to Never expose account identifiers or assume anomaly score establishes fraud..
NFR-01 deterministic run ID/seed, version hashes and negative fixtures; NFR-02 no private disclosure or automatic actions; AC-05 reject future/unauthorized inputs, exact replay and independent review.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $95k (development, data and maintenance); launch after 4 months; annual operating benefit net of direct incremental execution costs $110k, assumed from 600 exception-review hours × $150 plus $20k annual rework. Gross 24-month benefit $183.3k; net ROI +93.0% = (benefit−cost)/cost. At 50% benefit realization ROI -3.5%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $57.0k.
## Non-goals
No live action, legal certification, proven P&L or completed test. Never expose account identifiers or assume anomaly score establishes fraud.
