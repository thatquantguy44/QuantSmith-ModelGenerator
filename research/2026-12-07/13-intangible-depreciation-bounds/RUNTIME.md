# RUNTIME — B13 — US Intangible Capital Depreciation Identification Bounds
Proposed only; commands do not exist.
```bash
python -m qmg.research.intangible_depreciation_bounds.cli validate --config config.yaml
python -m qmg.research.intangible_depreciation_bounds.cli replay --synthetic --config config.yaml
python -m qmg.research.intangible_depreciation_bounds.cli evaluate --holdout --config config.yaml
```
Config: run_id, as_of_utc, source_ids, source_license, immutable vintage, decision_clock, train/holdout, costs, capacity_limits, seed, output_dir; domain schema as-filed R&D, capitalized software/intangibles, book equity, industry, delistings, return/ROIC outcomes. Specific clock: At EDGAR accession availability; annual/quarterly units align; estimates trained only past data; preserve missing R&D as missing.
Outputs: run_manifest.json, source_ledger.json, matched_baseline.json, candidate_metrics.json (ROIC MAE, rank stability, coverage, net turnover-adjusted return), gate_result.json, reviewer.md. Fail closed with FUTURE_DATA, RIGHTS_BLOCKED, INFEASIBLE, MISSING_COST or INSUFFICIENT_SAMPLE. Fixture R&D omitted versus zero; acquired intangible double count; delisted company. No actual runtime or data supplied.
