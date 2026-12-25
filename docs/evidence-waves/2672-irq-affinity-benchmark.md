# Wave: entry 2672 (2026-12-25)

## 2672. irq affinity required for benchmark isolation: removing irq processing from benchmark cores necessary for clean measurement — methodology — https://link.springer.com/article/10.1007/s10791-024-09471-4
- Grade: B+ (methodology)
- Bucket: measurement-methodology. Replication in browser benchmarking: latency spikes trace to interrupt handling on benchmark cores. Clean measurement requires cpu isolation plus irq removal — the two interact. Benchmark methodology for inference must control interrupt placement, validating the doctor's irq advisory context.
