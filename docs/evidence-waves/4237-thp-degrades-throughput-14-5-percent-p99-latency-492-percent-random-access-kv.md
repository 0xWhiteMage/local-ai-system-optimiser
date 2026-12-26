# Wave: entry 4237 (2026-12-26)

## 4237. thp degrades throughput by 14.5 percent and increases p99 latency by 492 percent in random-access key-value workloads: thp is harmful for the exact workload pattern of databases and caches — measurement — https://www.ijcaonline.org/archives/volume187/number131/chavali-ijca-2026-0d863fc2cc22.pdf

- Grade: A- (controlled measurement)
- Bucket: linux-memory. The thp negative quantified: random access workloads suffer massive degradation from thp making transparent hugepages inappropriate for database cache workloads — thp hurts random access. Latency explodes. Vendor warnings are correct.
