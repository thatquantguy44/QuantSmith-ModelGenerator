# 18 — American Option Dividend Assignment Liquidity Risk

**B — Domestic/global quant | US equity options | Priority 90/100 | Proposal only**

Proposed Python 3.11+ stack: numpy, scipy, statsmodels; shared pyarrow/duckdb for immutable snapshots and pytest for tests. Adapters expose read(source_id, as_of)->typed records; feature builder build(records, decision_at); baseline/candidate fit(train), predict(as_of_features); evaluator compare(predictions, realized, costs). Domain input contract_id, style, strike, expiry, multiplier, spot, dividend announcement/version, executable quote, exercise/assignment outcome; preserve unit and time metadata. Proposed pinning: resolve versions with uv lock in isolated environment; freeze hash-verified lock after compatibility tests, no guessed version or claimed installed package. No actual executable adapter, CLI or API implemented. Guard against European exercise style, special dividend adjustment, early exercise despite OTM, correlated assignment.
