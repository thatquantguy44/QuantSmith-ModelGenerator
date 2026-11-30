# RUNTIME — Cyber Incident 8-K Amendments and Equity/Credit Liquidity
**QMG-20261130-11 | B — Domestic/global quant markets | US listed equities and corporate credit | priority 96/100 | proposed design**

**Proposed modules, absent:** `qmg.sources.cyber_8k_credit_liquidity` for provider schema; `qmg.time.asof` for vintage join; `qmg.models.cyber_8k_credit_liquidity` for structured filing-delta event study with issuer clustering; `qmg.eval.market` for Incremental OOS event explanatory power, cost-adjusted spread, turnover, false incident extraction; `qmg.review.gates` for abstention. Shared CLI contract would read `config/cyber-8k-credit-liquidity.yaml` with `as_of`, `decision_time`, `source_manifest`, `rights`, `universe`, `costs`, `limits`, `holdout_end`. Credentials and private data must be injected only in a secure environment.

**Future example, not runnable today:** `python -m qmg.research --idea 11 --config config/cyber-8k-credit-liquidity.yaml --mode synthetic-shadow`

The actual repository contains no corresponding module or config. Required failure states include inaccessible cyber history, `available_at` violation, Fit credit OAS and equity liquidity in separate unit-consistent models; only post-acceptance filings, risk/issuer and borrow limits. and Pretend amendments are known at initial filing: any improvement flags leakage; exclude issuer from train when testing issuer. Run outputs, APIs, dependency pins, CI and shadow telemetry are **BLOCKED** pending implementation.
