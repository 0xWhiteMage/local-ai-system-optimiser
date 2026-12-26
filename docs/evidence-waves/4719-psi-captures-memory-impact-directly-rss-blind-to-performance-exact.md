# Wave: entry 4719 (2026-12-26)

## 4719. psi directly captures the impact of memory-access slowdown on applications while rss is structurally blind to memory shortage performance impact making psi the only honest pressure metric — production fleet analysis — https://dl.acm.org/doi/10.1145/3746651

- Grade: A (production fleet analysis, Meta TMO)
- Bucket: linux-memory. The monitoring verdict final: rss cannot measure memory pressure because it says nothing about performance impact while psi directly measures stall time — rss blind. psi honest. validated again.
