# Wave: entry 3283 (2026-12-26)

## 3283. memory reclaim granularity determines virtualization ballooning speed: 2mb granularity reclaims 143x faster than 4kib — virtio-balloon is page-granularity-bound — measurement — https://doi.org/10.1145/3689031.3717484

- Grade: A- (peer-reviewed measurement)
- Bucket: virtualization. The vm memory-reclaim mechanics quantified: per-page transition overhead dominates ballooning — memory granularity is the reclaim speed variable. Explains part of the vm inference tax: memory operations in virtualized environments carry per-page overheads the host does not pay. Hugepage-backed guests reclaim faster but fragment host memory.
