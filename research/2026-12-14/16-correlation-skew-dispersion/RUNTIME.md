# RUNTIME — Index Dispersion Hedge under Correlation-Skew Asymmetry
B — Domestic/global quant | US equity index options | ID 16
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

Proposed module `qmg.research.correlation_skew_dispersion.cli`; no executable implementation. Config: run_id, source_ids, available_at, train/holdout windows, seed, cost_config, constraints, data units; domain state index and constituent option bid/ask, weights, realized returns, strike/tenor, corporate actions; synchronized quotes before hedge.. Example future commands:
```bash
python -m qmg.research.correlation_skew_dispersion.cli validate --config config.yaml
python -m qmg.research.correlation_skew_dispersion.cli replay --synthetic --config config.yaml
python -m qmg.research.correlation_skew_dispersion.cli evaluate --holdout --config config.yaml
```
Outputs: manifest.json, source_ledger.json, paired_metrics.json (≥10% lower 95% ES with carry within 5%; no arbitrage violations), exceptions.json (non-PSD correlation and missing component quote), report.md. Fail closed on RIGHTS_BLOCKED, CLOCK_UNKNOWN, UNIT_INVALID, INFEASIBLE, INSUFFICIENT_SAMPLE. No live write adapters. Runtime performance thresholds to be benchmarked on synthetic fixtures.
