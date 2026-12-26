# Wave: entry 3945 (2026-12-26)

## 3945. the fraction of memory bandwidth a single core can draw varies significantly across architectures depending on cache hierarchy overlap design: intel nonoverlapping hierarchies limit single-core bandwidth more than amd rome — measurement — https://arxiv.org/pdf/2011.00243

- Grade: A- (controlled measurement)
- Bucket: linux-memory. The single-core bandwidth ceiling formalized: how much bandwidth one core can extract is a microarchitecture property — decode-relevant single-stream performance depends on per-core memory parallelism not just total bandwidth. Cpu inference performance is hierarchy-design-dependent. Bandwidth specifications are aggregate not per-core.
