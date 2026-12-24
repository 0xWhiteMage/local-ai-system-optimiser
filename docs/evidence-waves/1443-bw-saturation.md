# Wave: entry 1443 (2026-12-24)

## 1443. memory bandwidth saturates at a fraction of cores: adding threads beyond saturation only divides per-core share — stream scaling measurement — https://dl.acm.org/doi/pdf/10.1145/3731599.3767707
- Grade: A (peer-reviewed systematic measurement across server CPUs)
- Bucket: bandwidth-reality. The saturation shape of memory bandwidth: total STREAM throughput rises linearly at first then saturates — only a fraction of cores is needed to saturate system bandwidth, after which per-core bandwidth is system-limit divided by active cores. On EPYC the structure is per-CCD: each die's bandwidth is barely above single-core bandwidth. Inference thread-count scaling hits this wall: more threads than saturation just contend.
