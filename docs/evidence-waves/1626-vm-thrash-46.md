# Wave: entry 1626 (2026-12-24)

## 1626. memory thrashing cuts consolidated vm throughput 46 percent even without overcommitment: iowait spikes appear under read-only cpu-intensive workloads — interference study — https://doi.org/10.1109/cloud.2016.0045
- Grade: A- (peer-reviewed measurement)
- Bucket: virtualization. VM consolidation causes memory thrashing even when memory is NOT overcommitted — 46% throughput loss with mysterious CPU iowait under compute-intensive read-only workloads. Consolidation interference is the default, not the exception: shared-host inference inherits thrashing behavior invisible to guest-level monitoring.
