---
name: index-dividend-declaration-bridge
description: "Index Dividend Futures Declaration-to-Settlement Bridge research workflow for US index derivatives"
---
# Reusable research skill
**QMG-20261218-17 | B — Domestic/global quantitative research | US index derivatives | draft design, not implemented**

Trigger: Distinguish realized dividend points, declared and undeclared cash flows.

1. Read SPEC and source rights; reconstruct index members,divisor,declaration/ex-date,ordinary flag,contract calendar,quote; freeze announcement and membership as-of at decision time.
2. Build synthetic positive and negative fixtures, including settlement MAE, hedge RMSE, ES; special dividend/rebalance.
3. Run/verify baseline trailing seasonal dividend growth before candidate declared point bridge plus issuer hazard; compare advanced hierarchical suspension and hedge optimization only if warranted.
4. Freeze splits and costs, test hypothesis: Reduce settlement forecast MAE 10% versus seasonal baseline, no increase in hedge ES.
5. Stress membership and executable history licensing; declared dividends can change; abstain if source missing or identification fails.
6. Emit proposed run_manifest.json, metrics.json, claims.md, review.md and truthful HANDOFF. No executable skill assumed.
