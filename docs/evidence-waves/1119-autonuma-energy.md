# Wave: entry 1119 (2026-12-24)

## 1119. autonuma off reduces energy consumption 30 percent in spiking network simulation; supercomputers now expose per-job toggle — arxiv 2607.22275 — https://arxiv.org/html/2607.22275v1
- Grade: A- (peer-reviewed, production HPC deployment response)
- Bucket: numa. Automatic NUMA balancing interacts transiently with jemalloc thread-aware allocation, inflating runtime and energy by 30% in spiking network simulations — the effect is invisible to correctness and unnoticed in day-to-day research. The affected computing centres now expose AutoNUMA as a per-job user toggle rather than a machine-wide default — the institutional response validates per-workload rather than per-machine NUMA policy.
