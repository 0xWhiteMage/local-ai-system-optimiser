# Wave: entry 3481 (2026-12-26)

## 3481. psi memory pressure counts three specific stall causes — allocation-triggered reclaim io refaults and swap-ins — with some measuring partial stalls and full measuring total system unproductivity — vendor documentation — https://dl.acm.org/doi/10.1145/3746651

- Grade: A (Meta production documentation)
- Bucket: linux-memory. The psi semantics decomposed: full pressure is the strictly-unproductive-time signal while some pressure includes partial degradation — thresholds must specify which. Reclaim-caused stalls count even without swap so psi detects pressure earlier than swap-based signals. Validates the doctor detection design on semantics.
