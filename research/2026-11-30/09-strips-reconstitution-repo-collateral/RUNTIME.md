# RUNTIME — STRIPS Reconstitution and Coupon-Collateral Scarcity
**QMG-20261130-09 | A — Securities finance | US Treasury stripped principal/coupon securities | priority 89/100 | proposed design**

**Proposed modules, absent:** `qmg.sources.strips_reconstitution_repo_collateral` for provider schema; `qmg.time.asof` for vintage join; `qmg.models.strips_reconstitution_repo_collateral` for deterministic conversion cost and eligibility screen; `qmg.eval.market` for Net bp on matched par, settlement failures, quote depth, worst-case funding shortfall; `qmg.review.gates` for abstention. Shared CLI contract would read `config/strips-reconstitution-repo-collateral.yaml` with `as_of`, `decision_time`, `source_manifest`, `rights`, `universe`, `costs`, `limits`, `holdout_end`. Credentials and private data must be injected only in a secure environment.

**Future example, not runnable today:** `python -m qmg.research --idea 09 --config config/strips-reconstitution-repo-collateral.yaml --mode synthetic-shadow`

The actual repository contains no corresponding module or config. Required failure states include inaccessible strip history, `available_at` violation, All required legs and legal eligibility present; transformation and financing both settle before liability deadline. and Remove one coupon leg; candidate must abstain rather than invent a reconstitution. Run outputs, APIs, dependency pins, CI and shadow telemetry are **BLOCKED** pending implementation.
