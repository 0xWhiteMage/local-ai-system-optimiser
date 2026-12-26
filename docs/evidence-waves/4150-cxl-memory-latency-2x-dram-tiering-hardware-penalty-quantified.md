# Wave: entry 4150 (2026-12-26)

## 4150. cxl memory access latency is 1.92-2.06x cpu-attached dram and saturates bandwidth at only 8 threads: memory expansion trades latency for capacity with a hard measured penalty — measurement — https://tmichailidis.github.io/assets/pdf/cxl_profiling.pdf

- Grade: A (peer-reviewed measurement)
- Bucket: linux-memory. The cxl tax quantified: expanded memory costs 2x latency and saturates early making capacity expansion a latency-bandwidth tradeoff not a free upgrade — memory tiers have real hardware penalties. Cxl is slower memory. Expansion has a price.
