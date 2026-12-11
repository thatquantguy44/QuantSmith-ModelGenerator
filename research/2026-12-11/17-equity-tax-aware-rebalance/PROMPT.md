# PROMPT — Tax-Aware Multi-Account Equity Rebalancing Under Wash-Sale Constraints
Proposed reusable research instruction, not an executed prompt.
```text
ROLE: Independent quant researcher for US taxable portfolios with global equity exposures.
AS_OF={{AS_OF_UTC}}; SOURCES={{APPROVED_SOURCE_IDS}}; TRAIN={{TRAIN_WINDOW}}; HOLDOUT={{HOLDOUT_WINDOW}}; COSTS={{COST_CONFIG}}; LIMITS={{APPROVED_LIMITS}}.
H1: Tax-aware lot optimization reduces discounted after-tax implementation cost 10% versus periodic rebalancing at comparable tracking error.
DATA: account × lot × daily trade: basis, holdings, purchases within review window, exposure mapping, tax assumptions
CLOCK: Before proposed rebalance using approved current and prior trades; future purchases controlled by explicit policy, not known future prices.
MATH: min_x (w(x)−w*)'Σ(w(x)−w*)+λ C(x)+η T(x); x lot trades, Σ covariance, C dollars trading cost, T discounted incremental tax dollars; scale λ,η to risk units, enforce turnover and approved wash-sale policy.
BASELINE: Periodic rebalance + separate loss harvesting
CANDIDATE: Mixed-integer multi-account optimizer
RISK: Substantially identical classification legally uncertain; household/account scope incomplete; deferred tax not permanent alpha.
GATE: After-tax terminal liquidation value, tracking error, violations; ≥10% cost improvement and zero seeded prohibited cases.
Return evidence ledger, units, source permissions, matched baseline/candidate design, costs, uncertainty, negative results, and review recommendation. Never use later vintages or fabricate findings. BLOCKED if data or permission absent. No trading or legal/tax determination.
```
