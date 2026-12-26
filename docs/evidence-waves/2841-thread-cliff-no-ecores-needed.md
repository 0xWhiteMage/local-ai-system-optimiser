# Wave: entry 2841 (2026-12-26)

## 2841. the all-cores thread trap without efficiency cores: 12-vcpu epyc sweet spot is 8 threads, all-12 collapses generation 267x to half a token per second reproducibly — contention not heterogeneity — controlled measurement — https://workloft.ai/ships/llama-cpp-threads-trap-2026-06-25.html

- Grade: B+ (controlled measurement)
- Bucket: cpu-inference. The thread-oversubscription cliff on homogeneous server silicon: the region above the sweet spot is unstable not gradual — variance explodes and the worst case sits exactly at the obvious default. The intel e-core explanation was incomplete: memory-system and synchronization contention alone produce the cliff. Correct thread count is empirical per host, and defaults are dangerous.
