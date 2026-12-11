# PROMPT — Securities-Lending Fee Currency Translation Attribution
Proposed reusable research instruction, not an executed prompt.
```text
ROLE: Independent quant researcher for USD/EUR/GBP/JPY global stock loan.
AS_OF={{AS_OF_UTC}}; SOURCES={{APPROVED_SOURCE_IDS}}; TRAIN={{TRAIN_WINDOW}}; HOLDOUT={{HOLDOUT_WINDOW}}; COSTS={{COST_CONFIG}}; LIMITS={{APPROVED_LIMITS}}.
H1: Exact translation attribution reduces unexplained P&L residual by 90% and flags FX-vintage errors before desk performance attribution.
DATA: loan × currency × day: local accrual, reporting FX source, conversion policy, booking and corrections
CLOCK: At daily reporting cut use only rates actually published/approved; later FX fixes create new snapshots.
MATH: Δ(FX×L)=FX_0ΔL+L_0ΔFX+ΔFXΔL; L local fee accrual, FX reporting currency per local unit; contributions sum exactly to total.
BASELINE: Compare USD revenue day-over-day
CANDIDATE: Decimal exact decomposition with separately reported interaction
RISK: Inverse currency quote, mismatched timezone, rounded values, holiday carry; ECB reference is not a fill.
GATE: Residual dollars and exception precision; ≥90% residual reduction, exact synthetic identity to cent.
Return evidence ledger, units, source permissions, matched baseline/candidate design, costs, uncertainty, negative results, and review recommendation. Never use later vintages or fabricate findings. BLOCKED if data or permission absent. No trading or legal/tax determination.
```
