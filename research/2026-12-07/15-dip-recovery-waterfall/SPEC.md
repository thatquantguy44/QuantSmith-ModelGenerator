# SPEC — B15 — US Chapter 11 DIP Priority and Recovery Waterfall
Status: proposed; US distressed corporate credit.
## Decision and falsification
Headline debt/EBITDA overlooks court-authorized DIP priming and collateral priority; recovery estimates may misrank claims. H1: Court-order-aware priority waterfalls reduce held-out unsecured recovery MAE by 10% versus leverage-only estimates. H0: candidate fails the preregistered gate against credible baseline. ≥10% lower MAE, ≥98% priority extraction precision on adjudicated sample; no inferred missing order
## Model
R_j=min(C_j,max(A−Σ_{k≺j} R_k,0)) for strictly senior claims j, asset value A and claim cap C_j USD; pari passu group distributes pro rata; scenarios include disputed liens and admin costs; recovery rate R_j/C_j.
## Contract
case docket, motion/order date, DIP amount/priority, claims, asset scenario, confirmed plan and distributions. Only orders/documents publicly available by valuation date; distinguish motion from granted order; labels mature after actual distribution. Record source ID, observation/effective, published, available_at, ingestion and immutable revision. No later record in earlier decision. Missing permissions or material inputs block.
## Traceability
REQ-01 represent domain state and constraints; AC-01 exact synthetic state reconstruction including motion denied, same-rank pro rata, sealed document absent.
REQ-02 implement baseline Leverage and industry median recovery; AC-02 verify matched opportunity set and complete costs.
REQ-03 implement Evidence-extracted legal-priority waterfall and scenario bounds; AC-03 evaluate recovery MAE pp, interval coverage, extraction precision against gate ≥10% lower MAE, ≥98% priority extraction precision on adjudicated sample; no inferred missing order.
REQ-04 produce source-linked uncertainty and capacity report; AC-04 document Research sample 100 cases target; paid docket data and licensed bond histories gate scaling. and sensitivity to RECAP coverage selection; recoveries delayed; legal interpretation requires specialist..
NFR-01 deterministic run ID/seed, version hashes and negative fixtures; NFR-02 no private disclosure or automatic actions; AC-05 reject future/unauthorized inputs, exact replay and independent review.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $165k (development, data and maintenance); launch after 9 months; annual operating benefit net of direct incremental execution costs $100k, assumed from 400 analyst hours × $150 plus $40k annual avoided manual case work. Gross 24-month benefit $125.0k; net ROI -24.2% = (benefit−cost)/cost. At 50% benefit realization ROI -62.1%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $132.0k.
## Non-goals
No live action, legal certification, proven P&L or completed test. RECAP coverage selection; recoveries delayed; legal interpretation requires specialist.
