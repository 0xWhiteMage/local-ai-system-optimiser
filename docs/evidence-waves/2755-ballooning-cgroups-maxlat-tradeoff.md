# Wave: entry 2755 (2026-12-26)

## 2755. practical memory reclaim with ballooning and cgroups: average latency and throughput similar across configurations but maximum latency higher under both — the tail cost of reclaim measured — peer-reviewed measurement — https://doi.org/10.1109/icc59461.2026.11587261

- Grade: B+ (peer-reviewed measurement)
- Bucket: linux-memory. The reclaim tail tax documented: averages hide the cost — reclaim mechanisms preserve mean performance while inflating maximum latency. For latency-sensitive serving the average-preserving reclamation is the failure mode: utilization looks fine while tail slo burns. Replicates the compaction and direct-reclaim tail findings at the container layer: memory reclamation is a tail-latency event regardless of mechanism.
