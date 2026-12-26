# Wave: entry 3981 (2026-12-26)

## 3981. cgroup memory semantics undermine isolation expectations: memory is not reserved anonymous memory evicts page cache within limits and the os can steal cache across cgroups — measurement — https://doi.org/10.1109/iccnc.2017.7876184

- Grade: A- (controlled measurement)
- Bucket: linux-memory. The cgroup isolation gaps catalogued: container memory limits control maximum not guarantee while cache and swap behaviors leak across boundaries — inference processes in containers inherit unpredictable memory behavior. Cgroup limits are ceilings not reservations. Isolation is partial by design.
