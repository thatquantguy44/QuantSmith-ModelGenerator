---
name: lending-fee-fx-attribution
description: "Research workflow for Securities-Lending Fee Currency Translation Attribution; point-in-time validation and falsification."
---
# Reusable skill
Trigger: Reporting-currency revenue changes blend local fee economics, price movements and currency conversion.
1. Read SPEC and SOURCES; verify loan × currency × day: local accrual, reporting FX source, conversion policy, booking and corrections. 2. Apply clock: At daily reporting cut use only rates actually published/approved; later FX fixes create new snapshots. 3. Build deterministic fixture and Compare USD revenue day-over-day. 4. Run proposed Decimal exact decomposition with separately reported interaction only after baseline parity. 5. Challenge Inverse currency quote, mismatched timezone, rounded values, holiday carry; ECB reference is not a fill. 6. Evaluate Residual dollars and exception precision; ≥90% residual reduction, exact synthetic identity to cent. 7. Emit proposed manifest, comparison, claims ledger and BLOCKED/PASS/FAIL recommendation; human approves. Advanced extension: Symmetric Shapley decomposition of quantity, fee, price and FX with versioned rate lineage. Never invent outcomes or publish private inputs. Skill is documentation, not executable.
