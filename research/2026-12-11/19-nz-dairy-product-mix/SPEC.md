# SPEC — New Zealand Dairy Auction Product-Mix and NZD Risk
ID QMG-20261211-19; B — Domestic/global quant; New Zealand dairy exporters, NZD and commodities; status draft.
## Decision and falsification
Headline auction index mixes products with different importance for exporter revenue and margins.
H1: Predefined export-basket price surprises improve next-month NZD or exporter revenue-risk forecast MAE 10% versus aggregate auction change.
H0: Headline GDT index change + FX persistence is not materially worse at comparable opportunity, cost and risk.
## Mathematical contract
S_t=Σ_p w_{p,t−1}[Δlog P_pt−E_{t−1}Δlog P_pt]; P USD/tonne per product/contract, w pre-event fixed normalized product weight; Σw=1.
## Inputs and clocks
auction event × product × delivery period: product price, supply/volume, timestamp, historical basket, FX. At published event results, next executable market session; weights pre-event and never contemporaneous sold mix. Record observed_at, published_at, available_at, effective_at, source_id, version and license class; available_at must be no earlier than lawful actual receipt. Preserve missingness and corrections.
## Requirements and acceptance
- REQ-001: establish input grain, units and clock; AC-001 rejects future and invalid records.
- REQ-002: implement Headline GDT index change + FX persistence; AC-002 independent synthetic comparator with exact units and costs.
- REQ-003: implement Fixed-basket distributed lag; AC-003 compares on matched holdout with preregistered scope.
- REQ-004: AC-004 NZD volatility/revenue forecast MAE, net hedge cost; ≥10% improvement across held-out events.
- NFR-001: AC-005 reproducible configuration, event lineage and independent validation; fail closed on unknown permissions.
## Risks
Selection of traded products, contract month changes, FX reaction before result access; no fill claim.
## Economics
Illustrative only: total 24-month project cost $110k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $80k after 5 months. Lever: $40m illustrative eligible hedge exposure × 20bp annual net benefit = $80k/year. Base ROI 15.2%, 50% benefit ROI -42.4%, zero benefit −100%; break-even annual benefit $69.5k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.
No execution, legal/tax determination or financial performance claim.
