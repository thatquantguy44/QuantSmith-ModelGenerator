# SPEC — A01 — SFT Netting-Opinion Expiry and Exposure Bounds
Status: proposed; US / Canada / cross-border.
## Decision and falsification
Net exposure can be understated when a legal opinion expires or entity scope changes while positions remain open. H1: A versioned legal-scope engine detects all seeded unsupported offsets and cuts adjudicated false escalations by 20% versus static netting flags. H0: candidate fails the preregistered gate against credible baseline. 100% seeded invalid offsets caught; ≥20% fewer false escalations on adjudicated holdout; zero unauthorized netting
## Model
For scenario s, E_s=Σ_g max(Σ_{i∈g(s)} v_i,0); v_i is signed collateral-adjusted replacement value in USD, g(s) is a counsel-approved netting partition. Report [min_s E_s,max_s E_s]; unknown opinions force singleton treatment; no netting across entities without approval.
## Contract
agreement_version, jurisdiction, entity, opinion_effective/expiry, product_scope, signed_exposure_usd, approval_id. Before every limit check, only signed opinions received by t; never backfill a subsequently approved opinion. Record source ID, observation/effective, published, available_at, ingestion and immutable revision. No later record in earlier decision. Missing permissions or material inputs block.
## Traceability
REQ-01 represent domain state and constraints; AC-01 exact synthetic state reconstruction including expired opinion with future-dated renewal; two affiliates under separate agreements.
REQ-02 implement baseline Static counterparty netting flag; AC-02 verify matched opportunity set and complete costs.
REQ-03 implement Bitemporal scope evaluator with conservative scenario partitions; AC-03 evaluate unsupported-offset recall, false escalation rate, exposure bound width against gate 100% seeded invalid offsets caught; ≥20% fewer false escalations on adjudicated holdout; zero unauthorized netting.
REQ-04 produce source-linked uncertainty and capacity report; AC-04 document Synthetic 10k trades/500 sets; cap reviewer queue; no automatic capital recognition. and sensitivity to Legal opinions are not interchangeable across jurisdictions; labels require counsel..
NFR-01 deterministic run ID/seed, version hashes and negative fixtures; NFR-02 no private disclosure or automatic actions; AC-05 reject future/unauthorized inputs, exact replay and independent review.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $110k (development, data and maintenance); launch after 4 months; annual operating benefit net of direct incremental execution costs $120k, assumed from 600 reviewer hours × $150 plus $30k avoided rework per year, illustrative. Gross 24-month benefit $200.0k; net ROI +81.8% = (benefit−cost)/cost. At 50% benefit realization ROI -9.1%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $66.0k.
## Non-goals
No live action, legal certification, proven P&L or completed test. Legal opinions are not interchangeable across jurisdictions; labels require counsel.
