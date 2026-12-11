# SPEC — Taiwan Semiconductor Electricity Tariff Pass-Through
ID QMG-20261211-12; B — Domestic/global quant; Taiwan semiconductor foundries and supply chain; status draft.
## Decision and falsification
Electricity price changes impact fabrication costs heterogeneously depending on power intensity and contractual pass-through.
H1: Predetermined energy-intensity × tariff changes improve next-quarter gross-margin MAE 10% versus FX, utilization and revenue growth alone.
H0: Lagged margin + utilization + FX panel is not materially worse at comparable opportunity, cost and risk.
## Mathematical contract
ΔGM_i=α_i+β e_i Δp_t+γZ_i+ε; e kWh per revenue dollar, Δp tariff USD/kWh after conversion; implied margin impact dimensionless; use bounds when e missing.
## Inputs and clocks
issuer × quarter × tariff class: public tariff notices, power consumption/disclosures, revenue, capacity utilization, FX. After verified tariff announcement and relevant filing publication; treatment dates separate from implementation. Record observed_at, published_at, available_at, effective_at, source_id, version and license class; available_at must be no earlier than lawful actual receipt. Preserve missingness and corrections.
## Requirements and acceptance
- REQ-001: establish input grain, units and clock; AC-001 rejects future and invalid records.
- REQ-002: implement Lagged margin + utilization + FX panel; AC-002 independent synthetic comparator with exact units and costs.
- REQ-003: implement Exposure-weighted panel with tariff effective-date events; AC-003 compares on matched holdout with preregistered scope.
- REQ-004: AC-004 Margin MAE, out-of-issuer error; ≥10% improvement and sign stability; no causal claim absent parallel trends.
- NFR-001: AC-005 reproducible configuration, event lineage and independent validation; fail closed on unknown permissions.
## Risks
Tariff exposure and electricity intensity often undisclosed, contracts and energy hedges differ, customer price resets.
## Economics
Illustrative only: total 24-month project cost $145k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $100k after 7 months. Lever: $50m illustrative risk budget × 20bp annual avoided modeling loss = $100k/year; no trading alpha assumed. Base ROI -2.3%, 50% benefit ROI -51.1%, zero benefit −100%; break-even annual benefit $102.4k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.
No execution, legal/tax determination or financial performance claim.
