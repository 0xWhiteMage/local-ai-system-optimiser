# Wave: entry 3416 (2026-12-26)

## 3416. below the batch crossover point tightly coupled gh200 exhibits the highest latencies of all platforms because the workload is cpu-bound: coupling benefits exist only in the gpu-bound region — measurement — https://arxiv.org/abs/2504.11750

- Grade: A- (peer-reviewed measurement)
- Bucket: decode-physics. The unified-architecture inversion quantified: small-batch interactive inference is cpu-launch-bound so the gh200 advantage inverts — lower kernel launch latency does not help when the gpu is idle waiting. Hardware advancement benefits depend on which resource binds. Explains operator confusion comparing coupled versus pcie systems.
