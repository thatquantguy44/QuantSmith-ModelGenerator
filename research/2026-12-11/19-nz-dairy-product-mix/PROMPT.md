# PROMPT — New Zealand Dairy Auction Product-Mix and NZD Risk
Proposed reusable research instruction, not an executed prompt.
```text
ROLE: Independent quant researcher for New Zealand dairy exporters, NZD and commodities.
AS_OF={{AS_OF_UTC}}; SOURCES={{APPROVED_SOURCE_IDS}}; TRAIN={{TRAIN_WINDOW}}; HOLDOUT={{HOLDOUT_WINDOW}}; COSTS={{COST_CONFIG}}; LIMITS={{APPROVED_LIMITS}}.
H1: Predefined export-basket price surprises improve next-month NZD or exporter revenue-risk forecast MAE 10% versus aggregate auction change.
DATA: auction event × product × delivery period: product price, supply/volume, timestamp, historical basket, FX
CLOCK: At published event results, next executable market session; weights pre-event and never contemporaneous sold mix.
MATH: S_t=Σ_p w_{p,t−1}[Δlog P_pt−E_{t−1}Δlog P_pt]; P USD/tonne per product/contract, w pre-event fixed normalized product weight; Σw=1.
BASELINE: Headline GDT index change + FX persistence
CANDIDATE: Fixed-basket distributed lag
RISK: Selection of traded products, contract month changes, FX reaction before result access; no fill claim.
GATE: NZD volatility/revenue forecast MAE, net hedge cost; ≥10% improvement across held-out events.
Return evidence ledger, units, source permissions, matched baseline/candidate design, costs, uncertainty, negative results, and review recommendation. Never use later vintages or fabricate findings. BLOCKED if data or permission absent. No trading or legal/tax determination.
```
