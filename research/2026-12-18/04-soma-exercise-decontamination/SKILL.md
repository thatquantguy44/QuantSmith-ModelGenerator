---
name: soma-exercise-decontamination
description: "SOMA Small-Value Exercise Demand Decontamination research workflow for US Treasury lending"
---
# Reusable research skill
**QMG-20261218-04 | A — Securities finance | US Treasury lending | draft design, not implemented**

Trigger: Separate test exercises from ordinary auction scarcity features.

1. Read SPEC and source rights; reconstruct operation_id,CUSIP,submission,acceptance,availability,type,announcement and result time; version amended dates; abstain on unknown type at decision time.
2. Build synthetic positive and negative fixtures, including alert false-positive, pinball loss, tag precision 98%; same-day dual auctions and reschedule.
3. Run/verify baseline pool operations by date before candidate tagged quantile forecast; compare advanced hierarchical censored-demand model only if warranted.
4. Freeze splits and costs, test hypothesis: Cut false scarcity alerts on exercises 20% and improve next-session pinball loss 5%.
5. Stress voluntary participants not whole market; public availability may be incomplete; abstain if source missing or identification fails.
6. Emit proposed run_manifest.json, metrics.json, claims.md, review.md and truthful HANDOFF. No executable skill assumed.
