---
name: eu-rail-airline-yield
description: "Research workflow for EU Rail Entry and Airline Route Yield Substitution; point-in-time validation and falsification."
---
# Reusable skill
Trigger: Rail competition can reduce airline pricing power on substitutable corridors, beyond fuel or broad travel demand.
1. Read SPEC and SOURCES; verify corridor × month: actual service entry, journey time, passenger counts, historical fares/capacity, fuel, operator exposures. 2. Apply clock: At confirmed public entry or timetable publication for prospective forecasting; use as-known dates and releases. 3. Build deterministic fixture and Seasonal route demand/fuel regression. 4. Run proposed Staggered cohort event study and exposure-weighted panel only after baseline parity. 5. Challenge Rail service endogenous to demand, pandemic breaks, fare datasets and itinerary mix incomplete; public annual report lagged. 6. Evaluate Yield MAE, pretrend/placebo checks, ≥10% MAE improvement; no causal claim if identification fails. 7. Emit proposed manifest, comparison, claims ledger and BLOCKED/PASS/FAIL recommendation; human approves. Advanced extension: Synthetic control with spillover sensitivity and issuer revenue mapping. Never invent outcomes or publish private inputs. Skill is documentation, not executable.
