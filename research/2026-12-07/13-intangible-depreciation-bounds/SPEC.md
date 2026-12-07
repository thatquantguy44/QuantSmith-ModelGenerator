# SPEC — B13 — US Intangible Capital Depreciation Identification Bounds
Status: proposed; US equities.
## Decision and falsification
Intangible-adjusted value rankings depend heavily on unobservable useful lives; point estimates can create false precision. H1: A range of plausible industry-specific depreciation rates yields more stable net-of-cost value rankings and improves holdout ROIC forecast MAE by 5% versus fixed depreciation. H0: candidate fails the preregistered gate against credible baseline. ≥5% ROIC MAE improvement vs fixed model, rank coverage ≥60%; net return reported not assumed
## Model
K_i,t(δ)=(1−δ_s)K_i,t−1+R&D_i,t, δ_s∈[δlow_s,δhigh_s]; adjusted book B*=B+K minus already capitalized amount; rank intervals across δ; abstain if sign flips; no double count.
## Contract
as-filed R&D, capitalized software/intangibles, book equity, industry, delistings, return/ROIC outcomes. At EDGAR accession availability; annual/quarterly units align; estimates trained only past data; preserve missing R&D as missing. Record source ID, observation/effective, published, available_at, ingestion and immutable revision. No later record in earlier decision. Missing permissions or material inputs block.
## Traceability
REQ-01 represent domain state and constraints; AC-01 exact synthetic state reconstruction including R&D omitted versus zero; acquired intangible double count; delisted company.
REQ-02 implement baseline Standard book-to-market and fixed-depreciation intangible factor; AC-02 verify matched opportunity set and complete costs.
REQ-03 implement Partial-identification rank intervals and abstention; AC-03 evaluate ROIC MAE, rank stability, coverage, net turnover-adjusted return against gate ≥5% ROIC MAE improvement vs fixed model, rank coverage ≥60%; net return reported not assumed.
REQ-04 produce source-linked uncertainty and capacity report; AC-04 document Quarterly analysis; limit trade to liquid universe and turnover budget; licensed delisting history required. and sensitivity to Existing intangible factors are established; proposed novelty is uncertainty bounds, not capitalization itself..
NFR-01 deterministic run ID/seed, version hashes and negative fixtures; NFR-02 no private disclosure or automatic actions; AC-05 reject future/unauthorized inputs, exact replay and independent review.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $125k (development, data and maintenance); launch after 5 months; annual operating benefit net of direct incremental execution costs $100k, assumed from 500 analyst hours × $150 plus $25k annual model-validation savings. Gross 24-month benefit $158.3k; net ROI +26.7% = (benefit−cost)/cost. At 50% benefit realization ROI -36.7%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $78.9k.
## Non-goals
No live action, legal certification, proven P&L or completed test. Existing intangible factors are established; proposed novelty is uncertainty bounds, not capitalization itself.
