# Wave: entry 1703 (2026-12-24)

## 1703. numa balancing vma scan filters gated promotion in production: fixing intent separation moved dram bandwidth 150-200 to 250+ gb/s and cut latency 5ms to 800us-2ms on 768gb dram plus cxl database hosts — meta kernel patch series — https://lists.openwall.net/linux-kernel/2026/09/22/2751
- Grade: A- (vendor production measurement, kernel patch evidence)
- Bucket: numa. NUMA balancing's mechanisms were entangled: placement-avoidance filters silently blocked memory-tier promotion, saturating CXL while DRAM idled. Production impact was severe and the fix surgical. Reinforces the pattern that kernel memory-management automation carries production-scale misconfiguration risk invisible to operators — bandwidth distribution across tiers is the observable, not the balancer's own counters.
