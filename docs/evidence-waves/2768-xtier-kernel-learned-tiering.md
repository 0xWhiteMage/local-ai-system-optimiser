# Wave: entry 2768 (2026-12-26)

## 2768. xtier kernel-resident learned memory tiering: ebpf plus quantized mlp scores pages at microsecond latency, converges to low-churn placement, fastest in 14 of 18 configurations at tight dram ratios while moving 13-22x fewer pages — research measurement — https://arxiv.org/html/2609.27266

- Grade: B+ (systems research measurement)
- Bucket: memory-tiering. The tiering research frontier: even learned kernel-resident placement only wins clearly when memory is tight — at comfortable ratios the heuristics tie. Churn itself is the cost: winning systems move 13-22x fewer pages, meaning most tiering movement is waste. Migration costs are why reactive correction underperforms static good placement — the numa lesson replicated in cxl form.
