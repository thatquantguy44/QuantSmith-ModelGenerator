---
name: repo-haircut-rate-frontier
description: "Research workflow for Repo Haircut–Rate Joint Quote Frontier; point-in-time validation and falsification."
---
# Reusable skill
Trigger: A low quoted rate can require expensive additional collateral; comparing only rates misranks competing offers.
1. Read SPEC and SOURCES; verify RFQ × simultaneous quote pair: cash, collateral value, haircut convention, executable rate, term, fees, risk terms. 2. Apply clock: Before quote expiry; only alternatives executable at identical decision time. 3. Build deterministic fixture and Lowest eligible rate. 4. Run proposed Cost-normalized Pareto frontier only after baseline parity. 5. Challenge Negative haircut or alternative convention, expired quote, package/netting confounding; reject invalid conversion. 6. Evaluate Net cost per cash dollar, quote coverage; ≥5% improvement, no higher approved risk or legal violations. 7. Emit proposed manifest, comparison, claims ledger and BLOCKED/PASS/FAIL recommendation; human approves. Advanced extension: Hierarchical joint offer surface with constrained stochastic choice and uncertainty bounds. Never invent outcomes or publish private inputs. Skill is documentation, not executable.
