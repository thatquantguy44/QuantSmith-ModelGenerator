---
name: taiwan-chip-power-tariffs
description: "Research workflow for Taiwan Semiconductor Electricity Tariff Pass-Through; point-in-time validation and falsification."
---
# Reusable skill
Trigger: Electricity price changes impact fabrication costs heterogeneously depending on power intensity and contractual pass-through.
1. Read SPEC and SOURCES; verify issuer × quarter × tariff class: public tariff notices, power consumption/disclosures, revenue, capacity utilization, FX. 2. Apply clock: After verified tariff announcement and relevant filing publication; treatment dates separate from implementation. 3. Build deterministic fixture and Lagged margin + utilization + FX panel. 4. Run proposed Exposure-weighted panel with tariff effective-date events only after baseline parity. 5. Challenge Tariff exposure and electricity intensity often undisclosed, contracts and energy hedges differ, customer price resets. 6. Evaluate Margin MAE, out-of-issuer error; ≥10% improvement and sign stability; no causal claim absent parallel trends. 7. Emit proposed manifest, comparison, claims ledger and BLOCKED/PASS/FAIL recommendation; human approves. Advanced extension: Partial-identification bounds and causal event study with matched non-exposed peers. Never invent outcomes or publish private inputs. Skill is documentation, not executable.
