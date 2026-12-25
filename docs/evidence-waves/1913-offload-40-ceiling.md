# Wave: entry 1913 (2026-12-25)

## 1913. offload performance converges beyond 40 percent offload ratio regardless of technique: pcie physical limits bottleneck everything — uvm page-fault path significantly worse than all managed schemes — dak measurement — https://arxiv.org/abs/2604.26074
- Grade: A- (controlled measurement)
- Bucket: kv-cache. The offload ceiling replicated: implementation quality matters up to 40% offload but physics takes over beyond — all schemes converge to the pcie transfer floor. Uvm's fault-driven path confirmed worst. For capacity planning: offload can extend reach roughly 40% beyond vram usefully; beyond that you are buying memory at pcie latency prices and no software technique escapes it.
