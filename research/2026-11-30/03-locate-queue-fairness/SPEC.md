# SPEC — Concurrent Locate Queue Fairness and Capacity Allocation
**QMG-20261130-03 | A — Securities finance | US equity stock-loan locates | priority 95/100 | proposed design**

## Hypothesis and outcome
Does expiration-aware allocation cut expired capacity by >=15% without worsening the minimum borrower fill ratio by >2 pp versus timestamp FIFO? The unit of study and decision is US equity stock-loan locates; the proposed action is to allocate finite lendable shares among simultaneous eligible locate requests. The null is no improvement over Timestamp FIFO with hard capacity check.

## Mathematics (proposed, units must be checked)
$\max_{x_{jk}\ge0}\sum_{jk}x_{jk}(v_{jk}p_{jk}-c_{jk})-\lambda\max_j(\bar f-f_j);\quad\sum_jx_{jk}\le A_k$

Variables: x=shares promised to requester j from stock k; v=eligible fee; p=estimated conversion probability; c=processing cost; f=group fill ratio; A=verified available shares. Hard constraints: One share cannot satisfy two locates; legal priority, borrower caps, expiration, and audit order override objective. The equation is a research design, not a verified pricing identity or executable solver.

## Requirements and acceptance
- **REQ-03-1:** Freeze first-public snapshots of SEC Regulation SHO FAQ, FINRA public short interest and short sale volume context with `observed_at`, `published_at`, `available_at`, source version and rights tag.
- **REQ-03-2:** Evaluate the decision using Timestamp FIFO with hard capacity check and then min-cost flow with calibrated conversion probabilities, with No private lending quotes or client identities in public; all worked examples synthetic.
- **NFR-03-1:** Abort or abstain if an unavailable input, forbidden entitlement, stale mapping or breach of: One share cannot satisfy two locates; legal priority, borrower caps, expiration, and audit order override objective.
- **AC-03-1:** Stop if expired capacity reduction <15%, a protected group loses >2 pp fill, or duplicate commitment >0.
- **AC-03-2:** Pre-register negative test: Duplicate-inventory synthetic race and request-order randomization; assert zero over-allocation.

**Required data / decision clock:** Snapshot inventory at locate receipt; decision at microbatch close before request expiry; never use later borrow fills as inputs. Commercial gap: licensed stock-loan indicative fee, quote and short interest. Permissioned gap: approved timestamped locate, actual fill, revocation and inventory logs. **Main risk:** No private lending quotes or client identities in public; all worked examples synthetic.
