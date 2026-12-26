# Wave: entry 3477 (2026-12-26)

## 3477. co-located cpu inference degrades throughput up to 49 percent from dram-stall cycles not bandwidth exhaustion and once threads exceed physical cores scheduling overhead jumps 126.7x in one step — measurement — https://sol.sbc.org.br/index.php/eradse/article/view/47095

- Grade: B+ (controlled measurement)
- Bucket: cpu-inference. The core-oversubscription cliff quantified: throughput loss below the core count is memory-stall mediated and recoverable in principle but crossing the physical-core boundary is a one-step cliff — the thread-count optimum is exactly physical cores for bandwidth-bound inference. Scheduling effects are discontinuous not gradual.
