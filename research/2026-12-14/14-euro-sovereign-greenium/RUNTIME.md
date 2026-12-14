# RUNTIME — Euro Sovereign Greenium Liquidity-Matched Twin Curve
B — Domestic/global quant | Germany/France euro rates | ID 14
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

Proposed module `qmg.research.euro_sovereign_greenium.cli`; no executable implementation. Config: run_id, source_ids, available_at, train/holdout windows, seed, cost_config, constraints, data units; domain state bond issuance terms, point-in-time quotes and sizes, liquidity, matched universe; decision after synchronized executable quotes.. Example future commands:
```bash
python -m qmg.research.euro_sovereign_greenium.cli validate --config config.yaml
python -m qmg.research.euro_sovereign_greenium.cli replay --synthetic --config config.yaml
python -m qmg.research.euro_sovereign_greenium.cli evaluate --holdout --config config.yaml
```
Outputs: manifest.json, source_ledger.json, paired_metrics.json (≥10% lower holdout RMSE and positive after-cost paper value before execution), exceptions.json (missing twin, stale bid or mismatch duration), report.md. Fail closed on RIGHTS_BLOCKED, CLOCK_UNKNOWN, UNIT_INVALID, INFEASIBLE, INSUFFICIENT_SAMPLE. No live write adapters. Runtime performance thresholds to be benchmarked on synthetic fixtures.
