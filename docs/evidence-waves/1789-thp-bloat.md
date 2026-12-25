# Wave: entry 1789 (2026-12-25)

## 1789. thp always rss bloat measured: redis uses 102 versus 68 gib (1.54 fragmentation ratio) with p99 latency 1847 versus 312 microseconds; smaller allocations waste up to 511:1 per page — formal analysis with redis measurements — https://www.ijcaonline.org/archives/volume187/number131/chavali-ijca-2026-0d863fc2cc22.pdf
- Grade: A- (formal analysis + controlled measurements)
- Bucket: memory-management. The memory overhead mechanism quantified: internal fragmentation inside 2MiB pages means sparsely-used huge pages reserve memory the application never touches. Redis 50% memory amplification AND 6x p99 latency — the overhead and latency regressions are the same mechanism. Memory-capacity planning on THP-always systems must budget amplification that varies with allocation granularity.
