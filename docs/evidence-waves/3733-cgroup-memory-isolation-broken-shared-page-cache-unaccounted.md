# Wave: entry 3733 (2026-12-26)

## 3733. containers exceed cgroup memory limits through shared page cache which existing policy fails to account: memory isolation is structurally broken for containerized workloads — measurement — https://academic.hep.com.cn/fcs/EN/10.1007/s11704-022-2455-0

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The cgroup isolation gap documented: page cache shared across containers is charged arbitrarily so memory limits do not bound actual consumption — the isolation mechanism has holes at exactly the layer inference servers use. Memory accounting bugs are systematic not incidental. Container memory limits are weaker than documented.
