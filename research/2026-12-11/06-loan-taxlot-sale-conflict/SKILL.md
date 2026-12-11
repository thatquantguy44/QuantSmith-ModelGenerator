---
name: loan-taxlot-sale-conflict
description: "Research workflow for Lendable Tax-Lot Sale Conflict Allocator; point-in-time validation and falsification."
---
# Reusable skill
Trigger: Selling an on-loan tax lot may impose recall or replacement friction absent from tax-lot selection.
1. Read SPEC and SOURCES; verify account × lot × security: cost basis, holding period, on-loan quantity, availability, sale instruction, approved tax policy. 2. Apply clock: At approved sale instruction; use only predecision lot and loan states; no future gains or final recall confirmation. 3. Build deterministic fixture and Highest eligible basis lot first. 4. Run proposed Mixed-integer cost-aware lot selector only after baseline parity. 5. Challenge Wash-sale interaction, unobserved other accounts, fungible securities versus bookkeeping lot assignment; no automatic tax certification. 6. Evaluate Net modeled cost, settlement misses, tax-rule violations; ≥5% reduction and zero seeded eligibility breaches. 7. Emit proposed manifest, comparison, claims ledger and BLOCKED/PASS/FAIL recommendation; human approves. Advanced extension: Scenario stochastic recourse for return timing, tax consequences and replacement. Never invent outcomes or publish private inputs. Skill is documentation, not executable.
