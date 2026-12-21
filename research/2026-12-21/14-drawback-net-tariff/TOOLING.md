# 14 — US Duty Drawback Lag and Net Tariff Exposure

**B — Domestic/global quant | US import/export industrial equities | Priority 94/100 | Proposal only**

Proposed Python 3.11+ stack: polars, scipy, statsmodels; shared pyarrow/duckdb for immutable snapshots and pytest for tests. Adapters expose read(source_id, as_of)->typed records; feature builder build(records, decision_at); baseline/candidate fit(train), predict(as_of_features); evaluator compare(predictions, realized, costs). Domain input HTS code, tariff rate, import/export aggregates, issuer disclosure, eligible program, refund filing/payment evidence; preserve unit and time metadata. Proposed pinning: resolve versions with uv lock in isolated environment; freeze hash-verified lock after compatibility tests, no guessed version or claimed installed package. No actual executable adapter, CLI or API implemented. Guard against Ineligible tariff, duplicate claims, retroactive tariff revisions, export not qualifying.
