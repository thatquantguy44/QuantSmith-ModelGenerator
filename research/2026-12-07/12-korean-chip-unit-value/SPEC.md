# SPEC — B12 — Korean Semiconductor Export Unit-Value versus Volume Cycle
Status: proposed; South Korea / Asia semiconductor equities.
## Decision and falsification
Export dollar values mix price, volume and product composition, obscuring earnings-cycle signals. H1: Fixed-mix quantity and unit-value innovations improve next-quarter semiconductor margin MAE by 10% vs aggregate export growth. H0: candidate fails the preregistered gate against credible baseline. ≥10% lower MAE and stable sign under unit/mix sensitivity; halt if quantity coverage insufficient
## Model
U_h=V_h/Q_h USD per comparable unit; Δlog V_h=Δlog U_h+Δlog Q_h; aggregate using lagged HS shares w_h; predict firm margin in pp with FX/mix controls. Drop noncomparable quantity units.
## Contract
HS final code, value USD, quantity/unit, release revision, KRW, firm segment margins, historical mapping. First preliminary/revised release separately; HS mapping and segment weights fixed before period; no subsequent final data in early forecast. Record source ID, observation/effective, published, available_at, ingestion and immutable revision. No later record in earlier decision. Missing permissions or material inputs block.
## Traceability
REQ-01 represent domain state and constraints; AC-01 exact synthetic state reconstruction including HS recode or kg versus units; initial and final vintages differ.
REQ-02 implement baseline Lagged margins plus total semiconductor export growth; AC-02 verify matched opportunity set and complete costs.
REQ-03 implement Fixed-basket index decomposition and MIDAS panel; AC-03 evaluate margin MAE pp, direction accuracy, product coverage against gate ≥10% lower MAE and stable sign under unit/mix sensitivity; halt if quantity coverage insufficient.
REQ-04 produce source-linked uncertainty and capacity report; AC-04 document Monthly sector monitor; no daily signal; use licensed prices for trading scenario. and sensitivity to Unit values are not transaction prices; quality changes and memory mix confound..
NFR-01 deterministic run ID/seed, version hashes and negative fixtures; NFR-02 no private disclosure or automatic actions; AC-05 reject future/unauthorized inputs, exact replay and independent review.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $130k (development, data and maintenance); launch after 5 months; annual operating benefit net of direct incremental execution costs $120k, assumed from 600 analyst hours × $150 plus $30k annual avoided duplicated forecasts. Gross 24-month benefit $190.0k; net ROI +46.2% = (benefit−cost)/cost. At 50% benefit realization ROI -26.9%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $82.1k.
## Non-goals
No live action, legal certification, proven P&L or completed test. Unit values are not transaction prices; quality changes and memory mix confound.
