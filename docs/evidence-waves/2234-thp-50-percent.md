# Wave: entry 2234 (2026-12-25)

## 2234. thp always inflates memory footprint 50 percent in redis: rss 68.2 to 102.1 gib — on a 96gb system this triggers oom for a workload safe under base pages — measured — https://www.ijcaonline.org/archives/volume187/number131/chavali-ijca-2026-0d863fc2cc22.pdf
- Grade: A- (formal analysis with measurements)
- Bucket: memory-management. The thp memory-amplification cost quantified: internal fragmentation means small allocations waste most of each hugepage. Thp-always can convert a memory-safe workload into an oom-killed one purely through amplification. Relevant to inference: engine allocation patterns determine the amplification factor — large contiguous kv and weight allocations are fine, scattered small allocations are dangerous.
