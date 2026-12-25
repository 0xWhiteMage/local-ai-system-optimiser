# Wave: entry 2224 (2026-12-25)

## 2224. nagle batching counterproductive at low throughput but beneficial at high: static either-way policy suboptimal — dynamic toggling correct — measured on 100gbps — https://doi.org/10.1145/3713082.3730372
- Grade: A- (controlled measurement)
- Bucket: networking. Even the canonical tcp tuning wisdom (disable nagle) measured load-dependent: correct at low load, wrong at high load. The universal-tcp-tuning pattern breaks exactly like everything else — the right answer is dynamic or workload-shaped. Serving networks should measure their own load regime rather than copy the standard advice.
