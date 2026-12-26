# Wave: entry 4163 (2026-12-26)

## 4163. memory-intensive benchmarks scale linearly when cached but hit dram bandwidth wall when working set exceeds cache: scalability is memory-capacity-determined not compute-determined — measurement — https://acm-stag.literatumonline.com/doi/fullHtml/10.1145/3404397.3404422

- Grade: A (peer-reviewed measurement)
- Bucket: linux-memory. The cache-dram scalability transition documented: adding threads helps until working set exceeds cache then bandwidth becomes the binding constraint making thread scaling a memory-size decision — scalability is memory-capacity-gated. Cache size determines scaling. Bandwidth is the wall beyond cache.
