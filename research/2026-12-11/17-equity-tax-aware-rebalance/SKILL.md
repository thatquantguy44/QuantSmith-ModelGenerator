---
name: equity-tax-aware-rebalance
description: "Research workflow for Tax-Aware Multi-Account Equity Rebalancing Under Wash-Sale Constraints; point-in-time validation and falsification."
---
# Reusable skill
Trigger: Tracking error, transaction cost and cross-account tax-loss restrictions are often optimized independently.
1. Read SPEC and SOURCES; verify account × lot × daily trade: basis, holdings, purchases within review window, exposure mapping, tax assumptions. 2. Apply clock: Before proposed rebalance using approved current and prior trades; future purchases controlled by explicit policy, not known future prices. 3. Build deterministic fixture and Periodic rebalance + separate loss harvesting. 4. Run proposed Mixed-integer multi-account optimizer only after baseline parity. 5. Challenge Substantially identical classification legally uncertain; household/account scope incomplete; deferred tax not permanent alpha. 6. Evaluate After-tax terminal liquidation value, tracking error, violations; ≥10% cost improvement and zero seeded prohibited cases. 7. Emit proposed manifest, comparison, claims ledger and BLOCKED/PASS/FAIL recommendation; human approves. Advanced extension: Multi-period stochastic tax deferral valuation with tracking-risk budget. Never invent outcomes or publish private inputs. Skill is documentation, not executable.
