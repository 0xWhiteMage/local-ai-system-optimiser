# Wave: entry 2177 (2026-12-25)

## 2177. thp formal negative result consolidated: throughput degradation 14.5 percent, p99 latency plus 492 percent, 6x deadline miss rate, 38.4 percent memory overhead across four workload classes — formal analysis — https://www.ijcaonline.org/archives/volume187/number131/chavali-ijca-2026-0d863fc2cc22.pdf
- Grade: A- (formal analysis consolidating measurements)
- Bucket: memory-management. The thp-always-is-wrong case now exists as a formal negative result with a unified cost model: the failure modes (compaction latency spikes, overcommitment amplification, numa locality degradation) are structurally characterized, not just observed. Evidence quality for the thp-conservative posture is now about as strong as negative evidence gets — while the madvise positive path remains documented.
