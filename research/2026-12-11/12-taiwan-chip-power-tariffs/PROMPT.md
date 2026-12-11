# PROMPT — Taiwan Semiconductor Electricity Tariff Pass-Through
Proposed reusable research instruction, not an executed prompt.
```text
ROLE: Independent quant researcher for Taiwan semiconductor foundries and supply chain.
AS_OF={{AS_OF_UTC}}; SOURCES={{APPROVED_SOURCE_IDS}}; TRAIN={{TRAIN_WINDOW}}; HOLDOUT={{HOLDOUT_WINDOW}}; COSTS={{COST_CONFIG}}; LIMITS={{APPROVED_LIMITS}}.
H1: Predetermined energy-intensity × tariff changes improve next-quarter gross-margin MAE 10% versus FX, utilization and revenue growth alone.
DATA: issuer × quarter × tariff class: public tariff notices, power consumption/disclosures, revenue, capacity utilization, FX
CLOCK: After verified tariff announcement and relevant filing publication; treatment dates separate from implementation.
MATH: ΔGM_i=α_i+β e_i Δp_t+γZ_i+ε; e kWh per revenue dollar, Δp tariff USD/kWh after conversion; implied margin impact dimensionless; use bounds when e missing.
BASELINE: Lagged margin + utilization + FX panel
CANDIDATE: Exposure-weighted panel with tariff effective-date events
RISK: Tariff exposure and electricity intensity often undisclosed, contracts and energy hedges differ, customer price resets.
GATE: Margin MAE, out-of-issuer error; ≥10% improvement and sign stability; no causal claim absent parallel trends.
Return evidence ledger, units, source permissions, matched baseline/candidate design, costs, uncertainty, negative results, and review recommendation. Never use later vintages or fabricate findings. BLOCKED if data or permission absent. No trading or legal/tax determination.
```
