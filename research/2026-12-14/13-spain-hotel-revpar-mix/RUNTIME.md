# RUNTIME — Spain Hotel Occupancy–Room-Rate Mix Earnings Nowcast
B — Domestic/global quant | Spain and European hotel equities | ID 13
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

Proposed module `qmg.research.spain_hotel_revpar_mix.cli`; no executable implementation. Config: run_id, source_ids, available_at, train/holdout windows, seed, cost_config, constraints, data units; domain state INE regional/category ADR, room occupancy/RevPAR, issuer location mix, financials; use vintage published monthly after release.. Example future commands:
```bash
python -m qmg.research.spain_hotel_revpar_mix.cli validate --config config.yaml
python -m qmg.research.spain_hotel_revpar_mix.cli replay --synthetic --config config.yaml
python -m qmg.research.spain_hotel_revpar_mix.cli evaluate --holdout --config config.yaml
```
Outputs: manifest.json, source_ledger.json, paired_metrics.json (≥10% lower revenue MAE; reconcile reported RevPAR where comparable), exceptions.json (zero occupancy, category reweighting with unchanged rates), report.md. Fail closed on RIGHTS_BLOCKED, CLOCK_UNKNOWN, UNIT_INVALID, INFEASIBLE, INSUFFICIENT_SAMPLE. No live write adapters. Runtime performance thresholds to be benchmarked on synthetic fixtures.
