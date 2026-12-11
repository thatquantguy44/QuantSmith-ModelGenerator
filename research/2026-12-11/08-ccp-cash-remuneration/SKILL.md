---
name: ccp-cash-remuneration
description: "Research workflow for CCP Cash-Margin Remuneration Opportunity Cost; point-in-time validation and falsification."
---
# Reusable skill
Trigger: Cash posted as margin may earn different interest than its marginal funding cost; ignoring remuneration distorts cash-versus-security choices.
1. Read SPEC and SOURCES; verify member × margin account × day: balances, credited rates, value dates, eligible securities, haircuts, treasury rates. 2. Apply clock: Before authorized daily collateral decision; only published terms and available balances; reconcile realized credits later. 3. Build deterministic fixture and Fixed cash fraction. 4. Run proposed Linear collateral carry optimization only after baseline parity. 5. Challenge Interest treatment varies by account/CCP; do not assume SOFR remuneration or access to all collateral. 6. Evaluate Net carry, credit residual and coverage; ≥5% lower cost, zero coverage breaches. 7. Emit proposed manifest, comparison, claims ledger and BLOCKED/PASS/FAIL recommendation; human approves. Advanced extension: Scenario recourse for uncertain crediting schedules and liquidity minima. Never invent outcomes or publish private inputs. Skill is documentation, not executable.
