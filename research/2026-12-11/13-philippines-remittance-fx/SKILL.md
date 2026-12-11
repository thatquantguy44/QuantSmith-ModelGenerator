---
name: philippines-remittance-fx
description: "Research workflow for Philippines Remittance Origin Mix and PHP Risk; point-in-time validation and falsification."
---
# Reusable skill
Trigger: Headline USD remittance growth mixes source-country currency valuation, seasonal transfers and real income.
1. Read SPEC and SOURCES; verify country/source × reference month: BSP USD remittances, published time, source exchange rates, local FX. 2. Apply clock: At observed public monthly release, forecast following 30 days; not the reference month. 3. Build deterministic fixture and AR seasonal PHP volatility. 4. Run proposed Origin-weighted distributed lag only after baseline parity. 5. Challenge Reported sending countries may be intermediary banks; USD denomination need not equal source currency; apply zero/missing handling. 6. Evaluate Volatility MAE, calibration and FX hedge RMSE; ≥10% error reduction and stable sign on held-out regimes. 7. Emit proposed manifest, comparison, claims ledger and BLOCKED/PASS/FAIL recommendation; human approves. Advanced extension: Mixed-frequency hierarchical state-space with routing and conversion uncertainty. Never invent outcomes or publish private inputs. Skill is documentation, not executable.
