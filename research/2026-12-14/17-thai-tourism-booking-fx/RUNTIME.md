# RUNTIME — Thai Tourism Forward Bookings and Baht Receipt Risk
B — Domestic/global quant | Thailand EM FX | ID 17
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

Proposed module `qmg.research.thai_tourism_booking_fx.cli`; no executable implementation. Config: run_id, source_ids, available_at, train/holdout windows, seed, cost_config, constraints, data units; domain state BOT booking/occupancy release, arrivals, receipts, FX and tourism season; first release timestamp, quarter ahead target.. Example future commands:
```bash
python -m qmg.research.thai_tourism_booking_fx.cli validate --config config.yaml
python -m qmg.research.thai_tourism_booking_fx.cli replay --synthetic --config config.yaml
python -m qmg.research.thai_tourism_booking_fx.cli evaluate --holdout --config config.yaml
```
Outputs: manifest.json, source_ledger.json, paired_metrics.json (≥10% receipts RMSE reduction; FX Brier noninferior), exceptions.json (booking spike with cancellations and unavailable receipt vintage), report.md. Fail closed on RIGHTS_BLOCKED, CLOCK_UNKNOWN, UNIT_INVALID, INFEASIBLE, INSUFFICIENT_SAMPLE. No live write adapters. Runtime performance thresholds to be benchmarked on synthetic fixtures.
