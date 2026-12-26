# Wave: entry 3838 (2026-12-26)

## 3838. identical inference code runs 2.5x slower on a 32gb mac than 64gb because memory pressure triggers macos page compression of active kv pages: every decode step pays decompression with no error signal — measurement — https://arxiv.org/abs/2609.19169

- Grade: A- (controlled measurement)
- Bucket: macgpu. The apple memory-compression cliff documented: compression is not a graceful degradation but a per-step tax on the decode hot path — the workload fits in 64gb and thrashes silently in 32gb with no warning. Deployment capacity is a binary cliff not a gradient. Memory headroom on unified-memory inference is load-bearing, validating the macgpu headroom design.
