# Wave: entry 1724 (2026-12-24)

## 1724. kernel documentation self-warns: compaction proactiveness has non-trivial system-wide impact moving pages belonging to different processes, extreme values cause excessive background activity — official sysctl docs — https://kernel.org/doc/html/latest/admin-guide/sysctl/vm.html
- Grade: B+ (vendor documentation)
- Bucket: memory-management. Vendor-documented trade-off: even the kernel's own docs warn against the naive more-is-better reading. The kswapd/compaction family of knobs all share the shape — measurable benefit for allocation-heavy workloads, measurable cost for latency-sensitive ones, and the sysctl itself cannot know which you are.
