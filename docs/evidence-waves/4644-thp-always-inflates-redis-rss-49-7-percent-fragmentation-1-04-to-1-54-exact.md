# Wave: entry 4644 (2026-12-26)

## 4644. transparent hugepages always inflates redis resident memory by 49.7 percent from 68 to 102 gib with allocator fragmentation ratio rising 1.04 to 1.54 while madvise is statistically identical to never — measurement — https://www.ijcaonline.org/archives/volume187/number131/chavali-ijca-2026-0d863fc2cc22.pdf

- Grade: B+ (controlled measurement, multi-workload)
- Bucket: linux-memory. The thp memory cost exact beyond latency: automatic promotion inflates footprint 50 percent through internal fragmentation while opt-in madvise loses nothing making always strictly worse — rss plus 50 percent. madvise free. Default harmful.
