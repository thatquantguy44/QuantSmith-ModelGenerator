---
name: gold-reserve-quantity-factor
description: "Research workflow for Official Gold Reserve Quantity versus Valuation Factor; point-in-time validation and falsification."
---
# Reusable skill
Trigger: Rising dollar value of official gold may reflect price appreciation instead of net purchases.
1. Read SPEC and SOURCES; verify country × reserve reporting period: gold quantity/value, publication date, gold spot, real rates, coverage. 2. Apply clock: After each country's actual release; asynchronous countries not backfilled before publication. 3. Build deterministic fixture and Real yield and USD monthly regression. 4. Run proposed Quantity/valuation decomposition with lag-safe panel only after baseline parity. 5. Challenge Valuation methods differ, swaps and reclassification, missing official reporters; changes not necessarily market purchases. 6. Evaluate Out-of-sample RMSE, calibration, net-cost simulation; ≥5% RMSE improvement; publication-delay placebo. 7. Emit proposed manifest, comparison, claims ledger and BLOCKED/PASS/FAIL recommendation; human approves. Advanced extension: Mixed-frequency latent flow model with country reporting uncertainty. Never invent outcomes or publish private inputs. Skill is documentation, not executable.
