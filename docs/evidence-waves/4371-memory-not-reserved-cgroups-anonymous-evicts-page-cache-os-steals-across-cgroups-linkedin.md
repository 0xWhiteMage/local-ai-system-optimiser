# Wave: entry 4371 (2026-12-26)

## 4371. memory is not reserved for cgroups, anonymous memory evicts page cache within limits, and the os steals page cache across cgroups: container memory isolation is partial by design — measurement — https://doi.org/10.1109/iccnc.2017.7876184

- Grade: B+ (production measurement, LinkedIn)
- Bucket: linux-memory. The isolation gaps documented: cgroup memory limits are ceilings not reservations making container memory behavior unpredictable — limits are not reservations. Cache is shared. Isolation is partial.
