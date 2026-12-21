# 11 — PJM Capacity Accreditation and Generator Earnings Exposure

**B — Domestic/global quant | US power equities and credit | Priority 97/100 | Proposal only**

Proposed Python 3.11+ stack: polars, scipy, statsmodels; shared pyarrow/duckdb for immutable snapshots and pytest for tests. Adapters expose read(source_id, as_of)->typed records; feature builder build(records, decision_at); baseline/candidate fit(train), predict(as_of_features); evaluator compare(predictions, realized, costs). Domain input plant_id, zone, accreditation, delivery_year, auction price, commitment evidence, filing acceptance time; preserve unit and time metadata. Proposed pinning: resolve versions with uv lock in isolated environment; freeze hash-verified lock after compatibility tests, no guessed version or claimed installed package. No actual executable adapter, CLI or API implemented. Guard against Auction result leak, missing award, nameplate/accredited mix, double count contracts.
