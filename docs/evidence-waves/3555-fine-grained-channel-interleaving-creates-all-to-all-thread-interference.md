# Wave: entry 3555 (2026-12-26)

## 3555. memory controllers finely interleave requests across dram channels causing all-to-all thread interference where any thread can break any other thread locality: the hardware striping that prevents hot spots maximizes interference — measurement — https://doi.org/10.1145/2579672

- Grade: A- (peer-reviewed measurement)
- Bucket: cpu-inference. The memory-striping interference trap documented: hardware-level address interleaving optimizes average bandwidth while destroying per-thread locality — the design trade is deliberate. Partitioning at coarse channel granularity recovers isolation but forfeits striping benefits. Interference is architecturally embedded not incidental.
