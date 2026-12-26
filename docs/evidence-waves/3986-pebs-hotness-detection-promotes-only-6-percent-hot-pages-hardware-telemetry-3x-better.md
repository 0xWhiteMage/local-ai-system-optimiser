# Wave: entry 3986 (2026-12-26)

## 3986. pebs-based hot page detection promotes only 6 percent of actually hot pages despite 87 percent nominal accuracy: device-level memory telemetry achieves 2.94x better tiering performance than cpu sampling — measurement — https://arxiv.org/pdf/2508.09351

- Grade: A- (controlled measurement)
- Bucket: linux-memory. The hotness-telemetry gap quantified: the kernels primary instrumentation misses nearly all hot pages making software tiering structurally blind — memory management decisions rest on inaccurate observations. Kernel memory telemetry is inadequate for tiering. Hot page detection is measurement-limited.
