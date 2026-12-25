# Wave: entry 2636 (2026-12-25)

## 2636. memory locking practice documented for realtime applications: mlock prefaults at lock time eliminating runtime faults, locked memory survives memory pressure — vendor documentation — https://wiki.linuxfoundation.org/realtime/documentation/howto/applications/memory
- Grade: B+ (vendor realtime documentation)
- Bucket: memory-management. The memory locking mechanism documented: locking both prevents paging out and forces immediate population — eliminating fault latency variance entirely. The trade is explicit: locked memory is unreclaimable under pressure, so locking converts memory pressure into oom risk for everything else. Inference engines already mostly lock weights through cuda or mmap behavior — the marginal value of explicit locking is workload dependent. Advisory level evidence.
