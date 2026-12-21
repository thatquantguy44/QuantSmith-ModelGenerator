# 01 — SFT Settlement Clock Ambiguity and False-Fail Classification

**A — Securities finance | US securities finance / cross-border message feeds | Priority 97/100 | Proposal only**

BLOCKED for empirical validation: Custodian message schemas and calendar history; Approved adjudicated fail logs and timezone metadata. No entitlement, data licence, code, dependency lock, model fit, test, shadow run or production deployment verified. Synthetic fixtures may be constructed separately; no financial inference from them.
Known distinctions: Calendar bridge planned settlement feasibility; this classifies observed messages and ambiguity, not routes.
Reproduction design: capture approved source versions and hashes; as-of clock At each receipt compare only known cutoff notices and confirmed finality messages; later extensions become new versions.; fixed train/validation/holdout split, seed, baseline and candidate manifests; record negative results. Next owner should validate message_id, service, message_type, source_zone, offset, fold, local_time, business_date, received_at, finality_at, cutoff_version and fixture DST fold/gap, offset disagreement, Sunday funds business date, late cutoff notice. No credentials, restricted extracts or actual positions in public repository.
