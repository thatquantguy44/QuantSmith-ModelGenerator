# RUNTIME — A04 — Cash Equity versus Total-Return Swap Financing Frontier
Proposed only; commands do not exist.
```bash
python -m qmg.research.swap_cash_financing_frontier.cli validate --config config.yaml
python -m qmg.research.swap_cash_financing_frontier.cli replay --synthetic --config config.yaml
python -m qmg.research.swap_cash_financing_frontier.cli evaluate --holdout --config config.yaml
```
Config: run_id, as_of_utc, source_ids, source_license, immutable vintage, decision_clock, train/holdout, costs, capacity_limits, seed, output_dir; domain schema spot quotes, swap financing spread, dividend terms, reset dates, initial/variation margin, legal/tax treatment. Specific clock: Use executable quotes before decision; terms effective and received at t; never use realized dividends as expectations.
Outputs: run_manifest.json, source_ledger.json, matched_baseline.json, candidate_metrics.json (net annualized cost bps, hedge error, margin ES, feasible capacity), gate_result.json, reviewer.md. Fail closed with FUTURE_DATA, RIGHTS_BLOCKED, INFEASIBLE, MISSING_COST or INSUFFICIENT_SAMPLE. Fixture swap quote indicative only; dividend adjustment differs; fail closed. No actual runtime or data supplied.
