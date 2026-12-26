# Wave: entry 3177 (2026-12-26)

## 3177. memory ballooning at 4kib granularity reclaims only 0.95 gib/s versus 143x faster with 2mib pages: per-page hypervisor round trips dominate — measurement — https://doi.org/10.1145/3689031.3717484

- Grade: A- (peer-reviewed measurement)
- Bucket: virtualization. The vm memory-reclaim cost quantified: memory overcommit mechanisms pay per-page transition overheads making small-page ballooning nearly useless at scale — granularity is the dominant design variable. Explains vm inference memory behavior: dynamic memory adjustment is slow enough to interact with inference working-set changes. Virtualized inference inherits a memory-adjustment latency floor.
