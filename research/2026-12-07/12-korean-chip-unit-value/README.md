# Korean Semiconductor Export Unit-Value versus Volume Cycle
**B12 · Domestic/global quantitative markets · South Korea / Asia semiconductor equities · 96/100 · design only**
## Research question
Export dollar values mix price, volume and product composition, obscuring earnings-cycle signals. Decision hypothesis: Fixed-mix quantity and unit-value innovations improve next-quarter semiconductor margin MAE by 10% vs aggregate export growth.
## Mathematical specification
U_h=V_h/Q_h USD per comparable unit; Δlog V_h=Δlog U_h+Δlog Q_h; aggregate using lagged HS shares w_h; predict firm margin in pp with FX/mix controls. Drop noncomparable quantity units.
## Design
Data: HS final code, value USD, quantity/unit, release revision, KRW, firm segment margins, historical mapping. Availability: First preliminary/revised release separately; HS mapping and segment weights fixed before period; no subsequent final data in early forecast.
Baseline: Lagged margins plus total semiconductor export growth. Candidate: Fixed-basket index decomposition and MIDAS panel. Advanced: Hierarchical product-mix state-space and firm exposure model.
Metrics: margin MAE pp, direction accuracy, product coverage. Go/no-go: ≥10% lower MAE and stable sign under unit/mix sensitivity; halt if quantity coverage insufficient.
Risk: Unit values are not transaction prices; quality changes and memory mix confound.. Capacity: Monthly sector monitor; no daily signal; use licensed prices for trading scenario.
Difficulty: Medium. Production feasibility: High data prototype; medium quantity coverage. Publication potential: Trade price-index measurement and earnings forecasting.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $130k (development, data and maintenance); launch after 5 months; annual operating benefit net of direct incremental execution costs $120k, assumed from 600 analyst hours × $150 plus $30k annual avoided duplicated forecasts. Gross 24-month benefit $190.0k; net ROI +46.2% = (benefit−cost)/cost. At 50% benefit realization ROI -26.9%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $82.1k.
## Sources and novelty
- [Korea Customs Trade Statistics](https://www.tradedata.go.kr/cts/index_eng.do) — HS-code and country trade tables; validate physical unit and classification changes. (page checked 2026-12-07; actual dataset coverage and rights not verified).
- [KITA trade statistics FAQ](https://stat.kita.net/stat/guide/guide_19.screen) — Quantity availability differs by code granularity; use final HS codes and comparable units. (page checked 2026-12-07; actual dataset coverage and rights not verified).
- [Korea Customs November preliminary release, Dec 1 2026](https://www.customs.go.kr/kcs/na/ntt/selectNttInfo.do?bbsId=1362&mi=2891&nttSn=10185204&nttSnUrl=b03a9d261f991a110951aee142529601) — Preliminary November trade release; do not substitute subsequent final figures. (page checked 2026-12-07; actual dataset coverage and rights not verified).
Licensed: Licensed memory contract prices, company estimates and returns. Permissioned: Approved sector exposures for validation (not in public repository).
Batch 14 AI capex supply chain and Batch 20 inventories differ: decomposition of chip export value into comparable unit/quantity signals.
## Status
No data downloaded, implementation, empirical tests or realized economics. See [SPEC](SPEC.md), [EVALS](EVALS.md), [SOURCES](SOURCES.md), [AGENT](AGENT.md), [SKILL](SKILL.md), [PROMPT](PROMPT.md), [TOOLING](TOOLING.md), [WORKFLOW](WORKFLOW.md), [RUNTIME](RUNTIME.md), [PLAN](PLAN.md), [TASKS](TASKS.md), [ROADMAP](ROADMAP.md), [HANDOFF](HANDOFF.md).
