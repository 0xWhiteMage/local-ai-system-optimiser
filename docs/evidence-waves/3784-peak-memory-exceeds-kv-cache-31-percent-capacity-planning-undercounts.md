# Wave: entry 3784 (2026-12-26)

## 3784. peak device memory exceeds the theoretical kv cache size by 31 percent at long context: capacity planning from cache arithmetic alone undercounts real requirements — measurement — https://arxiv.org/abs/2611.37273

- Grade: B+ (controlled measurement)
- Bucket: kv-cache. The capacity-accounting gap documented: activation memory fragmentation and transient buffers add a third on top of theoretical cache at 64k tokens — sliding-window architectures cap cache growth at 512mb flat while full attention grows unbounded. Model architecture determines memory scaling law. Capacity margins must account for the overhead ratio.
