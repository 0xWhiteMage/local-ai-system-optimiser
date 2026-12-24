# Wave: entry 1594 (2026-12-24)

## 1594. thp always cost redis 14.5 percent throughput and 492 percent p99 latency with rss up 49.7 percent: formal negative result across four workload classes — formal analysis — https://www.ijcaonline.org/archives/volume187/number131/chavali-ijca-2026-0d863fc2cc22.pdf
- Grade: A- (formal analysis with systematic measurements)
- Bucket: memory-management. Quantified THP `always` costs: Redis throughput −14.5%, P99 latency +492%, P99.9 +613%, RSS +49.7% — internal fragmentation plus compaction spikes. The failure modes are structural (compaction latency spikes, overcommit amplification, NUMA locality degradation), not implementation bugs. Independent confirmation the project's tiering is correct: `always` is inappropriate for the majority of production workloads.
