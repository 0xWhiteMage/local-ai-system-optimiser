# Wave: entry 2766 (2026-12-26)

## 2766. on-demand compaction incurs very high latency for hugepage allocation on running systems: fragmentation means higher-order allocations fail or stall — kernel developer demonstration — https://nitingupta.dev/post/linux-kernel-hugepage-allocation-latencies/

- Grade: B+ (kernel developer demonstration)
- Bucket: linux-memory. The kernel-developer demonstration of why synchronous compaction is the tail-latency source: requesting hugepages on a fragmented running system forces the allocating thread to do compaction work inline — the latency lands on whoever allocates, whenever fragmentation has accumulated, which is why it correlates with uptime rather than load. Foundation evidence for the proactive-compaction work the same author later upstreamed — the problem was demonstrated before it was fixed.
